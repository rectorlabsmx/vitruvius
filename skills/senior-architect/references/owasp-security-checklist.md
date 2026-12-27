# OWASP Cybersecurity Assessment & Threat Modeling Guide

Use this guide when the `owasp` or `all` module is active.

> **Critical rule**: Report only vulnerabilities, control gaps, or weaknesses **backed by real evidence** in code, configuration, IaC, or cloud inventory. If a control cannot be observed in available artifacts (e.g., external WAF or IdP configuration), tag it `[UNVERIFIED]` instead of assuming it is present or absent.

---

## 1. Threat Modeling (STRIDE + Trust Boundaries)

Align threat modeling directly with the C4 architecture (when `c4` or `archify` also runs):
1. **Critical Assets (Crown Jewels)**: PII/financial data, credentials/tokens, cryptographic keys, transactional integrity, availability of business-critical endpoints.
2. **Attack Surface & Trust Boundaries**:
   - Internet -> Edge / WAF / Gateway
   - Edge -> Internal services
   - Service A -> Service B (especially across projects)
   - Application -> Database / Storage / Third-party APIs
   - CI/CD -> Artifact registry -> Production
3. **STRIDE Matrix per Critical Flow**:
   - **S**poofing (Identity impersonation)
   - **T**ampering (Modification of data, messages, or build artifacts)
   - **R**epudiation (Lack of tamper-evident audit trails)
   - **I**nformation Disclosure (Exposure of sensitive data)
   - **D**enial of Service (Resource exhaustion / missing rate limits)
   - **E**levation of Privilege (Vertical/horizontal privilege escalation, IDOR/BOLA, excessive IAM)

---

## 2. OWASP Coverage (Applied to the Actual Stack)

### A. OWASP Top 10 (2021) — Web Applications
Assess every applicable category with evidence (`file:line`):
- **A01 — Broken Access Control**: Missing object-level authorization (IDOR), role bypass, permissive CORS (`*` with credentials), path traversal, exposed admin endpoints.
- **A02 — Cryptographic Failures**: Unencrypted sensitive data in transit/at rest, disabled/weak TLS (`rejectUnauthorized: false`), obsolete algorithms (MD5/SHA1 for passwords, ECB), hardcoded keys.
- **A03 — Injection**: SQLi (string-concatenated queries), NoSQLi, Command Injection (`exec`/`shell=True`), LDAP/Template injection, XSS (`dangerouslySetInnerHTML`, unsanitized `innerHTML`).
- **A04 — Insecure Design**: Missing business-logic limits, lack of idempotency/anti-abuse controls, absence of defense in depth.
- **A05 — Security Misconfiguration**: Debug mode enabled, missing security headers (CSP, HSTS, X-Frame-Options), unnecessary exposed ports/services, public storage buckets, insecure defaults.
- **A06 — Vulnerable and Outdated Components**: Dependencies with known CVEs or EOL runtimes (`package-lock`, `requirements`, `pom.xml`, outdated container base images).
- **A07 — Identification and Authentication Failures**: Weak JWT validation (`alg: none`, unchecked `iss`/`aud`/`exp`), missing session rotation/expiration, missing MFA or brute-force protection.
- **A08 — Software and Data Integrity Failures**: Unsafe deserialization, unpinned CI/CD action versions (not pinned to commit SHA), unsigned artifacts, or webhooks without HMAC signature verification.
- **A09 — Security Logging and Monitoring Failures**: Missing security event logging (failed logins, privilege changes), PII/tokens/passwords leaked into logs, missing alerting.
- **A10 — Server-Side Request Forgery (SSRF)**: Outbound HTTP fetches to user-controlled URLs without allowlists or blocking of private IP ranges / cloud metadata endpoints (`169.254.169.254`).

### B. OWASP API Security Top 10 (2023) — *Mandatory for REST/GraphQL/gRPC APIs*
- **API1 — BOLA** (Broken Object Level Authorization)
- **API2 — Broken Authentication**
- **API3 — BOPLA** (Broken Object Property Level Authorization / Mass Assignment / Excessive Data Exposure)
- **API4 — Unrestricted Resource Consumption** (missing rate limits, unbounded pagination, uncapped GraphQL depth/complexity)
- **API5 — BFLA** (Broken Function Level Authorization)
- **API6 — Unrestricted Access to Sensitive Business Flows**
- **API7 — SSRF**
- **API8 — Security Misconfiguration**
- **API9 — Improper Inventory Management** (exposed legacy/shadow API versions)
- **API10 — Unsafe Consumption of APIs** (blind trust of third-party responses without schema validation or timeouts)

### C. OWASP Cloud-Native, Kubernetes & CI/CD — *When Docker/K8s/Cloud/Pipelines exist*
- Containers running as `root`, `privileged: true`, missing `readOnlyRootFilesystem`, excessive Linux capabilities.
- Secrets embedded in env vars, manifests, or Git history instead of Secret Manager / KMS.
- Wildcard IAM permissions (`*:*`), shared roles across services, IMDSv1 enabled.
- CI/CD pipelines with over-scoped secrets, untrusted PR code execution, or unsigned deployments without approvals.

### D. OWASP ASVS Reference (Level 1 / 2 / 3)
State the target ASVS level appropriate for the system's criticality (e.g., L1 baseline, L2 sensitive/B2B data, L3 high-assurance financial/healthcare) and summarize the primary gaps against that target.

---

## 3. Standardized Finding Format

Document each finding using this structure:

```markdown
### [SEC-XXX] Concise Finding Title
- **Severity**: Critical | High | Medium | Low | Informational (estimated CVSS or risk justification)
- **OWASP / CWE Classification**: e.g., `OWASP A01:2021 Broken Access Control` / `API1:2023 BOLA` / `CWE-639`
- **Affected Project / Component**: `<project>` / `<service>`
- **Evidence**: `path/to/file.ext:L42-L58` (or cloud resource / config reference)
- **Technical Description**: Exactly what happens and why it poses a security risk.
- **Exploitation Scenario & Impact**: How an attacker could exploit it and the CIA impact.
- **Concrete Remediation**: Specific code, architecture, or config fix (include a minimal snippet or policy when helpful).
- **Verification**: How to prove the fix works (unit/integration test, SAST/DAST check, policy check).
```

---

## 4. Security Executive Summary

Begin `04-owasp-security-assessment.md` with:
1. **Severity Count Table** (`Critical`, `High`, `Medium`, `Low`, `[UNVERIFIED]`).
2. **OWASP Category Compliance Matrix** (`Pass`, `Partial`, `Gap`, `N/A`, `[UNVERIFIED]`).
3. **Prioritized Remediation Plan**:
   - **P0 — Immediate (24–72h)**: Exposed secrets, RCE/Injection, auth bypass, public databases/buckets.
   - **P1 — Short Term (1–2 weeks)**: BOLA/BFLA, rate limiting, JWT/TLS/CORS hardening, critical CVEs.
   - **P2 — Structural (1–3 months)**: ASVS L2 alignment, automated SAST/SCA/IaC checks in CI, secret rotation, inter-service zero-trust.
