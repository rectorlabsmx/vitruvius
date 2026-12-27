# Trade-offs, Quality Attributes & ADR Framework

Use this guide when the `tradeoffs` or `all` module is active.

## 1. Quality Attribute Matrix (ATAM-lite)

Evaluate the As-Is architecture against business-critical quality attributes. Rate each attribute (`Strong`, `Acceptable`, `At Risk`, `Critical`, or `[UNVERIFIED]`) backed by concrete code or infrastructure evidence:

| Quality Attribute | What to Inspect in the Evidence |
| :--- | :--- |
| **Scalability** | In-memory state / local sessions, database bottlenecks, partitioning/sharding, autoscaling, sync vs. queued processing, connection pool limits. |
| **Availability & Resilience** | Single points of failure (SPOFs), multi-AZ/multi-region posture, timeouts, retries with backoff + jitter, circuit breakers, idempotency, graceful shutdown, backups, RPO/RTO. |
| **Performance & Latency** | N+1 query patterns, caching strategy, oversized payloads, deep synchronous microservice chains, DB indexing, serverless cold starts. |
| **Data Consistency** | Distributed transactions, saga/outbox patterns, eventual vs. strong consistency, concurrent writes to shared databases. |
| **Maintainability & Evolvability** | Cross-module/cross-project coupling, structural tech debt, API/contract versioning, automated test coverage, domain boundary clarity. |
| **Operability & Observability** | Structured logs with correlation IDs, RED/USE metrics, distributed tracing (OpenTelemetry), health probes (`/health`, `/ready`), alerts, and runbooks. |
| **Security by Design** | Defense in depth, least privilege, network segmentation, secrets management (cross-referenced with `owasp` when active). |
| **Cost Efficiency (FinOps)** | Over-provisioning, cross-AZ/egress transfer costs, orphaned resources, unbounded log retention, expensive query patterns. |

---

## 2. Explicit Trade-Off Analysis

No architecture is free of trade-offs. For each major architectural decision observed in the codebase or infrastructure, document:

### Trade-Off Template
- **Observed current decision**: What approach is implemented today (with `file:line` or infrastructure evidence).
- **What it optimizes (Benefits gained)**: Why this choice makes sense in the current context (e.g., operational simplicity, fast time-to-market, strong consistency).
- **What it sacrifices (Costs & limitations)**: What is traded away (e.g., temporal coupling, vertical throughput ceiling, high fixed cost, vendor lock-in).
- **Sensitivity Point / Breaking Point**: Under what load, team size, data volume, or failure condition this decision will break down.
- **Recommended alternative (if risk outweighs benefit)**: Target option, quantifiable migration trigger, and the **new trade-off** introduced by the alternative.

---

## 3. Architectural Risk & Tech Debt Register

Consolidate all findings into a prioritized table:

| ID | Risk / Tech Debt | Project(s) | Likelihood | Impact | Severity | Evidence | Suggested Mitigation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ARC-01` | ... | ... | High/Med/Low | High/Med/Low | Critical/High/Med/Low | `path:line` | ... |

---

## 4. Architecture Decision Records (ADRs)

Draft **3 to 7 high-leverage ADRs** for the most impactful decisions that should be formalized or changed:

```markdown
### ADR-XXX: [Clear Decision Title]
- **Status**: Proposed | Accepted (Retroactive on As-Is) | Superseded
- **Context**: Problem statement, current constraints, and observed evidence.
- **Decision**: Concrete architectural action.
- **Alternatives Considered**:
  1. Option A — Pros / Cons
  2. Option B — Pros / Cons
- **Consequences & Trade-offs**:
  - Positive: ...
  - Negative / Accepted costs: ...
- **Verification Criteria**: How to measure or validate that the decision succeeded.
```

---

## 5. Prioritized Roadmap

Group recommendations into three horizons:
1. **Quick Wins (0–30 days)**: Low effort, high risk reduction or stability gain (e.g., timeouts, health checks, missing indexes, targeted decoupling).
2. **Short Term (1–3 months)**: Moderate structural improvements (e.g., observability baseline, outbox/queues, boundary cleanup).
3. **Medium/Long Term (3–6+ months)**: Larger architectural shifts gated on real business or scale triggers (avoid speculative over-engineering).
