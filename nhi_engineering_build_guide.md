# 🛠️ NHI Platform: Extensive Engineering Build Guide
## Step-by-Step Execution Plan to Build the MVP

---

> [!IMPORTANT]
> This is a comprehensive, step-by-step engineering build guide. It translates the product blueprint into a concrete technical execution plan. This guide is designed for the founding engineering team to take from Day 1 to a working Beta in roughly 12–14 weeks.

---

## Table of Contents
1. [Tech Stack Selection](#1-tech-stack-selection)
2. [Phase 0: Local Environment & Architecture Setup](#2-phase-0-local-environment--architecture-setup)
3. [Phase 1: Core Foundation & Data Models (Weeks 1-2)](#3-phase-1-core-foundation--data-models-weeks-1-2)
4. [Phase 2: Discovery Engine & Connectors (Weeks 3-5)](#4-phase-2-discovery-engine--connectors-weeks-3-5)
5. [Phase 3: Graph Ingestion & Risk Engine (Weeks 6-8)](#5-phase-3-graph-ingestion--risk-engine-weeks-6-8)
6. [Phase 4: Policy Engine & Governance (Weeks 9-10)](#6-phase-4-policy-engine--governance-weeks-9-10)
7. [Phase 5: Frontend Dashboard (Weeks 11-12)](#7-phase-5-frontend-dashboard-weeks-11-12)
8. [Phase 6: Deployment & CI/CD (Weeks 13-14)](#8-phase-6-deployment--cicd-weeks-13-14)

---

## 1. Tech Stack Selection

To build this quickly, securely, and at high performance for polling millions of APIs, we need a specific, modern stack.

| Component | Technology | Why We Chose It |
| :--- | :--- | :--- |
| **Backend Services** | **Go (Golang)** | High concurrency for running thousands of API discovery jobs simultaneously; very low memory footprint. |
| **Relational Database** | **PostgreSQL 16** | Core transactional data: user accounts, tenant configs, policy definitions, audit logs. |
| **Graph Database** | **Neo4j** | Natively handles deep relationship queries ("Show me what resources this identity can reach in 3 hops"). |
| **Policy Engine** | **Open Policy Agent (OPA)** | Industry standard for policy-as-code (Rego). Easy for customers to customize rules later. |
| **Frontend Framework** | **Next.js (React) + TypeScript** | Standard for modern B2B SaaS. SSR for fast initial loads. |
| **Graph Visualization** | **React Flow** | To render the complex identity/resource dependency graphs visually on the frontend. |
| **Message Broker** | **Apache Kafka (or Redpanda)** | Event streaming for real-time audit log ingestion (CloudTrail, GitHub events). |
| **Infrastructure** | **Kubernetes (EKS) + Terraform** | Container orchestration for scaling ingestion workers dynamically based on load. |

---

## 2. Phase 0: Local Environment & Architecture Setup

**Goal:** Get every engineer's local machine ready to run the entire platform with one command.

### Step 2.1: The Local `docker-compose.yml`
Create a master `docker-compose.yml` that boots the core infrastructure dependencies locally.

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: nhi_admin
      POSTGRES_PASSWORD: localpassword
      POSTGRES_DB: nhi_core
    ports: ["5432:5432"]

  neo4j:
    image: neo4j:5
    environment:
      NEO4J_AUTH: neo4j/localpassword
    ports: ["7474:7474", "7687:7687"]

  opa:
    image: openpolicyagent/opa:latest
    command: ["run", "--server", "--log-level=debug"]
    ports: ["8181:8181"]

  redpanda:
    image: vectorized/redpanda:latest
    command: ["redpanda", "start", "--overprovisioned", "--smp", "1"]
    ports: ["9092:9092", "9644:9644"]
```

### Step 2.2: Go Monorepo Structure
Set up a Go workspace (`go work init`) for the backend. Even though it's a microservices architecture, start with a monorepo for velocity.

```text
/nhi-platform
 ├── /cmd                 # Entrypoints for microservices
 │    ├── /api-server     # REST/GraphQL API for frontend
 │    ├── /discovery      # Worker that runs connector scans
 │    └── /risk-engine    # Evaluates identities and updates scores
 ├── /pkg                 # Shared libraries
 │    ├── /graphdb        # Neo4j client wrappers
 │    ├── /postgres       # SQL queries / ORM
 │    └── /opa            # OPA evaluation client
 ├── /internal
 │    ├── /connectors     # AWS, GitHub, Azure integration code
 │    └── /models         # Shared Go structs (Identity, Resource, etc)
 ├── /frontend            # Next.js application
 └── docker-compose.yml
```

---

## 3. Phase 1: Core Foundation & Data Models (Weeks 1-2)

**Goal:** Create the core data schemas and the basic API server.

### Step 3.1: PostgreSQL Schema (Core Configuration)
Create the migrations for the relational database. This holds configuration, not the live graph.

*   `tenants` (ID, Name, CreatedAt)
*   `users` (ID, TenantID, Email, Role)
*   `integrations` (ID, TenantID, Platform [aws, github], Config JSON, Status)
*   `policies` (ID, TenantID, RegoCode, IsActive)

### Step 3.2: Neo4j Schema (The Identity Graph)
Define the constraints and indexes for Neo4j. This is where the magic happens.

```cypher
// Create constraints for uniqueness and fast lookups
CREATE CONSTRAINT FOR (i:Identity) REQUIRE i.global_id IS UNIQUE;
CREATE CONSTRAINT FOR (r:Resource) REQUIRE r.global_id IS UNIQUE;
CREATE CONSTRAINT FOR (o:Owner) REQUIRE o.email IS UNIQUE;

// Node Types you will create later:
// (Identity), (Resource), (Owner), (Credential)

// Edge Types you will create later:
// [:OWNS], [:HAS_CREDENTIAL], [:CAN_ACCESS], [:DEPENDS_ON]
```

### Step 3.3: API Server Base
Build the core Go API server using a framework like Echo, Gin, or standard library `net/http` (Go 1.22+).
*   Implement JWT-based authentication middleware.
*   Create endpoints: `POST /api/v1/integrations` (to configure a new AWS account or GitHub org).

---

## 4. Phase 2: Discovery Engine & Connectors (Weeks 3-5)

**Goal:** Build the engine that reaches into cloud environments and pulls down data.

### Step 4.1: The Connector Interface
Define a strict Go interface that all connectors must implement.

```go
type Connector interface {
    // Authenticate verifies the credentials are valid
    Authenticate(ctx context.Context, config map[string]string) error
    
    // Discover fetches all identities, credentials, and permissions
    Discover(ctx context.Context) (*DiscoverySnapshot, error)
    
    // Platform returns the name (e.g., "AWS", "GitHub")
    Platform() string
}

type DiscoverySnapshot struct {
    Identities  []models.Identity
    Credentials []models.Credential
    Resources   []models.Resource
    Edges       []models.Relationship // e.g., Identity -> CAN_ACCESS -> Resource
}
```

### Step 4.2: Build the AWS Connector
Use the official `aws-sdk-go-v2`.
1.  **Enumerate IAM Roles:** Call `iam.ListRoles`. Filter out AWS-managed service roles to focus on customer-created roles.
2.  **Enumerate IAM Users/Access Keys:** Call `iam.ListUsers` and `iam.ListAccessKeys`. These are prime targets for stale credentials.
3.  **Enumerate Policies:** Call `iam.ListAttachedRolePolicies` to understand what the identity can do.

### Step 4.3: Build the GitHub Connector
Use the `go-github` library.
1.  **Enumerate OAuth Apps & Integrations:** Pull installed GitHub Apps.
2.  **Enumerate CI/CD Secrets:** Map repository secrets (note: you can't read the secret value, but you can read metadata like when it was created/updated).
3.  **Enumerate Deploy Keys:** Call `/repos/{owner}/{repo}/keys`.

### Step 4.4: The Ingestion Pipeline
When a Connector returns a `DiscoverySnapshot`, the `discovery` worker must push this data to Kafka/Redpanda.
*   Topic: `discovery.snapshots`
*   Why Kafka? Decouples the slow API polling from the database writes, preventing DB locks and allowing the risk engine to process async.

---

## 5. Phase 3: Graph Ingestion & Risk Engine (Weeks 6-8)

**Goal:** Write the discovered data into Neo4j and calculate risk scores.

### Step 5.1: Graph Writer Worker
Write a worker that consumes from `discovery.snapshots` and executes Cypher queries to update Neo4j.

*Important Pattern:* Use Neo4j `MERGE` statements to ensure idempotency. If an identity exists, update its properties; if not, create it.

```cypher
// Example Cypher generated by Go worker
MERGE (i:Identity {global_id: $ident_id})
SET i.name = $name, i.platform = $platform, i.last_active = $last_active

MERGE (r:Resource {global_id: $res_id})
SET r.name = $res_name, r.type = $res_type

MERGE (i)-[rel:CAN_ACCESS]->(r)
SET rel.permissions = $perms
```

### Step 5.2: The Risk Scoring Engine
Create the `/risk-engine` microservice. It listens to Neo4j updates and calculates a 0-100 score.

**Implement the Scoring Logic in Go:**
1.  **Age Penalty:** If a credential is > 90 days old, add 30 points. If > 365 days, add 80 points.
2.  **Privilege Penalty:** Query the graph. Does this identity have a path to a highly sensitive resource (e.g., `AdministratorAccess` or a bucket tagged `PII`)? Add 50 points.
3.  **Activity Penalty:** Query CloudTrail logs (if integrated). Has this identity been inactive for 60 days? Add 40 points.

Write the final `risk_score` back to the Identity node in Neo4j.

---

## 6. Phase 4: Policy Engine & Governance (Weeks 9-10)

**Goal:** Evaluate policies against the identity graph to trigger alerts.

### Step 6.1: Rego Policy Definitions
Write the default policies in Rego (OPA's language).

```rego
package nhi.governance

# Deny if a credential is older than 90 days
violation[{"id": id, "reason": "credential_too_old"}] {
    cred := input.credentials[_]
    id := cred.id
    now_ns := time.now_ns()
    created_ns := time.parse_rfc3339_ns(cred.created_at)
    
    # 90 days in nanoseconds
    age_ns := now_ns - created_ns
    age_ns > 7776000000000000 
}
```

### Step 6.2: OPA Evaluation Worker
1.  A cron job runs every hour.
2.  It pulls the current state of identities from Neo4j (as JSON).
3.  It posts the JSON to the OPA server: `POST http://opa:8181/v1/data/nhi/governance`.
4.  OPA returns a list of `violations`.

### Step 6.3: Action/Alert Engine
For every violation returned by OPA:
1.  Record the violation in PostgreSQL (`alerts` table).
2.  If the tenant has a Slack integration configured, format a rich block-kit message and post it to their Slack webhook.

---

## 7. Phase 5: Frontend Dashboard (Weeks 11-12)

**Goal:** Build the UI that makes the CISOs and Security Engineers say "Wow."

### Step 7.1: Next.js + Tailwind CSS Setup
Create a modern, dark-mode focused UI. Security tools need to look premium. Use `shadcn/ui` for rapid, beautiful component building.

### Step 7.2: The Dashboard Overview
*   **Total NHIs metric:** A big counter.
*   **Risk Distribution Chart:** A donut chart (Recharts) showing Critical (Red), High (Orange), Medium (Yellow), Low (Green).
*   **Top 10 Riskiest Identities:** A data table sorting identities by risk score descending.

### Step 7.3: The Identity Detail Page & Graph Viewer
When a user clicks an identity, they need to see *why* it's risky.
1.  Fetch the node and its 1st/2nd degree relationships from the Go API.
2.  Use **React Flow** to render a visual graph:
    `[Identity Node] ---> [Key Node] ---> [S3 Bucket Node]`
3.  Highlight the risky paths in red (e.g., if the Key is old, or the Bucket is public).

---

## 8. Phase 6: Deployment & CI/CD (Weeks 13-14)

**Goal:** Push the platform to a production-grade cloud environment (likely AWS or GCP).

### Step 8.1: Dockerization
Ensure every Go service and the Next.js frontend has an optimized `Dockerfile` (using multi-stage builds to keep Go image sizes under 50MB).

### Step 8.2: Infrastructure as Code (Terraform)
Write Terraform to provision the cloud infrastructure for the SaaS platform:
*   **EKS (Kubernetes):** To run the Go microservices and Next.js frontend.
*   **RDS (Aurora PostgreSQL):** Managed database for core data.
*   **Neo4j Aura or MSK/Neptune:** A managed graph database (Aura is highly recommended for startups to avoid Neo4j operational overhead).
*   **MSK (Managed Kafka):** For the event streaming.

### Step 8.3: CI/CD Pipeline (GitHub Actions)
```yaml
name: Deploy to EKS
on:
  push:
    branches: [ main ]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Go binaries
        run: go build ./cmd/...
      - name: Run Tests
        run: go test ./...
      - name: Build & Push Docker Images
        run: # Docker build and push to ECR
      - name: Update K8s Manifests & Apply
        run: kubectl apply -f k8s/
```

---

## 🚀 MVP Launch Checklist

- [ ] Connectors can successfully ingest AWS and GitHub without crashing.
- [ ] Neo4j accurately represents the relationship between identities, credentials, and resources.
- [ ] Risk scores calculate accurately based on age and privilege.
- [ ] OPA flags violations successfully.
- [ ] Frontend dashboard loads in under 2 seconds.
- [ ] You can onboard a new "tenant" locally and securely separate their data.

> [!TIP]
> **Performance Note on Neo4j:** When writing to Neo4j in Phase 3, do not do single inserts. Use UNWIND in Cypher to batch insert 1,000+ nodes/edges at a time. Enterprise environments have hundreds of thousands of NHIs, and single-row inserts will bottleneck your ingestion pipeline instantly.
