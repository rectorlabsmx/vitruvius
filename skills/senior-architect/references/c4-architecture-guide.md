# As-Is Architecture & C4 Modeling Guide

Use this guide when the `c4` or `all` module is active.

## 1. As-Is Architecture Description

Document the **actual** current state of the system (not the desired target state), citing source files or infrastructure definitions as evidence:

1. **System Overview & Business Purpose**: Problem solved, primary users, business criticality, and known SLAs/SLOs (tagged `[CONFIRMED]` or `[UNVERIFIED]`).
2. **Project / Repository Catalog** (mandatory for multi-project analyses):
   - Table with columns: `Project`, `Role`, `Language/Framework`, `Runtime`, `Repository/Path`, `Owner/Team`, `Direct Dependencies`.
3. **Consolidated Technology Stack**: Languages, frameworks, databases, queues/brokers, caches, gateways, CI/CD, and observability (logs, metrics, traces).
4. **Critical End-to-End Flows (3 to 5 key flows)**:
   - Step-by-step path (`actor -> entry point -> authentication -> business logic -> persistence/events -> response`), including protocols (`HTTPS`, `gRPC`, `AMQP`, `Kafka`) and communication style (synchronous vs. asynchronous).
5. **External Integrations & Contracts**: Third-party APIs, webhooks, Identity Providers (OAuth2/OIDC/SAML), payment gateways, ERP/CRM systems, and known limits (rate limits, timeouts, retries).
6. **Data Architecture**: Engines, core schemas/entities, data ownership (who writes vs. who reads; whether any databases are shared across services), retention, and backup strategy.
7. **Deployment Topology**: Environments (`dev`, `staging`, `prod`), containers/serverless/VMs, load balancers, CDN, regions/zones, and network boundaries.

---

## 2. C4 Model Levels

Maintain strict naming and identifier consistency across all C4 levels (and with Archify node IDs when the `archify` module also runs).

### Level 1 — System Context
- **Audience**: Technical and non-technical stakeholders.
- **Contents**:
  - **People / Actors** (end users, administrators, operators, external integrators).
  - **Software Systems in Scope** (for multi-project analyses, represent the ecosystem as one or more cohesive software systems matching real domain boundaries).
  - **External Systems** (IdP, payments, email, SaaS services, legacy systems).
  - **Relationships**: Direction, business intent, and high-level protocol.
- **Required table**: `Element | Type (Person/System/External) | Responsibility | Trust Boundary`.

### Level 2 — Container Diagram
> In the C4 model, a "Container" is a separately deployable/runnable unit or datastore (SPA, mobile app, API, microservice, worker, database, cache, broker, object bucket)—**not** necessarily a Docker container.

- **Contents**:
  - Every runnable application/service and datastore across the system or projects in scope.
  - Concrete technology per container (e.g., `Next.js 15`, `Go 1.23 Fiber`, `PostgreSQL 16`, `Redis 7`, `Kafka`).
  - Visual/logical grouping by **project/domain** and **network zone** (DMZ/Public, Private App Tier, Data Tier).
  - Explicit relationships with protocol, authentication mechanism, and pattern (`HTTPS/JSON + JWT`, `gRPC + mTLS`, `SQL/TLS`, `Kafka Avro`).
- **Required table**: `Container | Source Project | Technology | Port/Endpoint | Publicly Exposed | Persistence/State | Evidence`.

### Level 3 — Component Diagram
- **Scope**: Generate Level 3 for **critical containers** (e.g., core API, domain engine, auth service, or gateway). Skip Level 3 for trivial wrappers or simple CRUD services unless explicitly requested.
- **Contents**:
  - Internal modules, controllers/handlers, domain services, adapters, repositories, security middlewares, and external clients.
  - Direct mapping to actual source directories/packages (`src/auth/*`, `internal/orders/*`).
  - Identification of tight coupling, circular dependencies, or architectural layer violations.

### Level 4 — Code / Deployment (Optional)
- Include only when:
  - Explicitly requested by the user, **or**
  - A critical core (complex state machine, cryptographic/authorization engine, multi-region cloud deployment topology) genuinely warrants a class/entity view or C4 Deployment Diagram.

---

## 3. Multi-Project Analysis Rules

When analyzing **2 or more projects**:
1. **Unified Context (L1)**: A single Level 1 showing how all projects coexist relative to users and external systems.
2. **Consolidated Containers (L2)**: A unified Level 2 map highlighting:
   - Inter-project communication (synchronous and asynchronous).
   - Shared resources (shared databases, brokers, buckets, Redis—flagging unintended coupling).
   - Federated identity / token propagation across projects.
3. **Selective Components (L3)**: One Level 3 per high-complexity or high-criticality service/project.
4. **Inter-Project Dependency Matrix**: Table `Source -> Target | Type (HTTP/Event/Shared DB/Shared Lib) | Contract | Coupling Risk`.
