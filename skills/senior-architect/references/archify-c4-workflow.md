# Interactive C4 Diagramming with Archify (`tt-a1i/archify`)

Use this guide when the `archify` or `all` module is active.

## 1. Archify Approach to C4

**Archify** (`tt-a1i/archify`) compiles structured JSON IR (Intermediate Representation) specs into **self-contained interactive HTML** artifacts with deterministic layout validation, clean edge routing, and visual quality gates.

For C4 architecture, use Archify's native **`levels`** capability:
- Rather than crowding a single canvas (>12–14 nodes), model each C4 level as its own `architecture` diagram file, validated individually.
- A `*.levels.json` manifest links levels together (e.g., clicking the system in **C1 Context** drills down into **C2 Containers**, and clicking a critical container in **C2** drills down into **C3 Components**).

---

## 2. Pre-Check: Detect Archify in the Environment

Before generating JSON IR files, check whether Archify is available locally:

1. **Check active skills**: If an `archify` skill is installed and available in your current agent environment, **read its `SKILL.md` and local JSON schemas** so you match the exact syntax of the installed version.
2. **Otherwise, search common local installation paths**:
   - `.agents/skills/archify/bin/archify.mjs`
   - `~/.agents/skills/archify/bin/archify.mjs`
   - `.claude/skills/archify/bin/archify.mjs`
   - `~/.claude/skills/archify/bin/archify.mjs`
   - `.cursor/skills/archify/bin/archify.mjs`
   - `~/.cursor/skills/archify/bin/archify.mjs`
   - `~/.codex/skills/archify/bin/archify.mjs`
   - `.github/skills/archify/bin/archify.mjs`
   - `~/.gemini/config/skills/archify/bin/archify.mjs`
   - `which archify` or `./node_modules/.bin/archify`

### Case A: Archify IS installed
Run the full compile-and-validate pipeline (Sections 3 and 4) strictly following the schema documented in the installed Archify `SKILL.md`.

### Case B: Archify is NOT installed
1. Inform the user clearly that Archify (`tt-a1i/archify`) was not found locally and share the install command:
   ```bash
   npx skills add tt-a1i/archify -g
   ```
2. **Never simulate or fabricate** an Archify compilation output.
3. Generate `02-diagrams/archify-c4-spec.md` containing a complete **Structured C4 Blueprint for Archify** (stable node IDs, trust boundary groups, protocol/auth edge labels, `levels` drill-down map C1 -> C2 -> C3, and code evidence) ready to compile once Archify is installed.
4. Only if the user explicitly asks for a temporary fallback diagram while installing Archify, provide one (e.g., Mermaid C4) and label it clearly as temporary.

---

## 3. Designing C4 Diagrams for Archify

### Visual Budget & Consistency
- **Density budget**: Keep each canvas between **6 and 14 nodes** for executive and engineering readability. If C2 exceeds 14 containers (common in multi-project systems), split C2 by **domain or project** and link each view from C1 via `levels`.
- **Stable ID prefixes** (kept consistent with `01-c4-architecture-as-is.md`):
  - People: `person-*`
  - Systems: `sys-*` / `ext-*`
  - Containers: `ctr-*`
  - Datastores & messaging: `db-*`, `cache-*`, `queue-*`, `bucket-*`
  - Components: `cmp-*`
- **Trust Boundaries**: Visually group nodes by network/trust zone (`Internet / Untrusted`, `DMZ / Edge`, `Private App Subnet`, `Data Tier`, `External SaaS`) so the same diagrams feed directly into OWASP/STRIDE threat modeling.
- **Rich node and edge annotations**:
  - Every node includes: name, primary technology, brief responsibility, and source/cloud evidence reference.
  - Every edge includes: business action/purpose, protocol (`HTTPS`, `gRPC`, `AMQP`, `SQL`), and security mechanism (`OIDC/JWT`, `mTLS`, `IAM Role`, `API Key`, `TLS 1.3`).

### Recommended Artifact Map

| C4 Level | JSON IR File | Archify Type | Drill-Down Link (`levels`) |
| :--- | :--- | :--- | :--- |
| **C1 Context** | `c1-context.json` | `architecture` | Clicking `sys-<name>` -> opens `c2-containers.json` |
| **C2 Containers** | `c2-containers.json` | `architecture` | Clicking `ctr-<service>` -> opens `c3-components-<service>.json` |
| **C3 Components** | `c3-components-<svc>.json` | `architecture` | Internal modules mapped to real source directories |
| **Critical Flows** *(optional)* | `seq-<flow>.json` / `dataflow-<flow>.json` | `sequence` / `data-flow` | Auth, payment, or complex async pipelines |
| **C4 Manifest** | `system.levels.json` | `levels` | Compiles everything into `architecture-c4.html` |

---

## 4. Compilation & Validation Pipeline (when Archify is present)

Run Archify's deterministic CLI using the discovered path to `bin/archify.mjs`:

1. **Draft / Author JSON IR**:
   Use Archify's `draft` command (if provided) or author each JSON IR file strictly matching the installed Archify schema.
2. **Validate & Compile Individual Levels**:
   ```bash
   node <archify-path>/bin/archify.mjs finalize architecture 02-diagrams/c1-context.json 02-diagrams/c1-context.html --quality showcase --json
   node <archify-path>/bin/archify.mjs finalize architecture 02-diagrams/c2-containers.json 02-diagrams/c2-containers.html --quality showcase --json
   # Repeat for each C3 / sequence / data-flow diagram
   ```
   - If validation reports errors (line crossings, label collisions, ambiguous corridors, broken references), **fix the JSON IR and re-run** until all quality gates pass cleanly.
3. **Assemble Multi-Level C4 (`levels`)**:
   ```bash
   node <archify-path>/bin/archify.mjs deliver levels 02-diagrams/system.levels.json 02-diagrams/architecture-c4.html --quality showcase --json
   ```
4. **Final Verification**:
   - Confirm `architecture-c4.html` exists, CLI JSON output reports zero validation errors, and every parent node drills down to the intended child level.
   - Provide the path to the compiled HTML file so the user can open and inspect it in a browser.
