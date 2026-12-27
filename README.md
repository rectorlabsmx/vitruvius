# Vitruvius — Senior Architect Agent Skill

> *Firmitas* (Resilience & Security) · *Utilitas* (Architecture & Cloud) · *Venustas* (Clarity & Diagrams)

**Vitruvius** is an LLM- and agent-agnostic skill following the open [Agent Skills (`agentskills.io`)](https://agentskills.io) standard. It turns your AI coding assistant into a **Senior Systems, Software, and Cybersecurity Architect** capable of auditing one or multiple repositories and producing evidence-backed architectural and security deliverables.

Works across **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **GitHub Copilot**, and any agent supporting `SKILL.md`.

---

## Modules

Run a **full end-to-end audit** (`all`) or invoke **any single module independently**:

| Module | What It Produces |
| :--- | :--- |
| `c4` | **As-Is Architecture & C4 Model** (L1 Context, L2 Containers, L3 Components, optional L4 Code/Deployment) |
| `archify` | **Interactive C4 Diagrams** compiled to self-contained HTML via [Archify](https://github.com/tt-a1i/archify) (`levels` drill-down C1 -> C2 -> C3) |
| `tradeoffs` | **Quality Attribute Matrix (ATAM-lite)**, explicit architectural trade-offs, risk register, ADRs, and prioritized roadmap |
| `owasp` | **STRIDE Threat Model & OWASP Assessment** (Web Top 10 2021, API Security Top 10 2023, Cloud-Native/K8s/CI-CD, ASVS) |
| `cloud-inventory` | **Cloud Infrastructure Inventory** via live read-only CLI inspection (AWS, GCP, Azure, Kubernetes) or offline IaC/document ingestion |

---

## Core Design Principles

- **Evidence-first**: Every component, flow, and finding cites verifiable artifacts (`file:line`, IaC resources, or read-only outputs).
- **Explicit uncertainty tags**: Distinguishes `[CONFIRMED]`, `[INFERRED]`, `[ASSUMED]`, and `[UNVERIFIED]` facts consistently.
- **Strictly read-only & secret-safe**: Prohibits cloud mutations and never reads or prints secret values.
- **Progressive disclosure**: Loads only the reference guide(s) required for the requested module(s), keeping token usage low across models.
- **Multilingual output**: Written in standard English for universal compatibility; responds and writes deliverables in the user's language.

---

## Installation

### Option 1: Multi-agent CLI (recommended)

```bash
npx skills add rectorlabsmx/vitruvius
```

Install globally across all projects:

```bash
npx skills add rectorlabsmx/vitruvius -g
```

### Option 2: Manual copy

Copy `skills/senior-architect/` into your agent's skills directory:

| Agent / Tool | Project-level path | Global path |
| :--- | :--- | :--- |
| Universal / Antigravity | `.agents/skills/senior-architect/` | `~/.gemini/config/skills/senior-architect/` |
| Claude Code | `.claude/skills/senior-architect/` | `~/.claude/skills/senior-architect/` |
| Cursor | `.cursor/skills/senior-architect/` | `~/.cursor/skills/senior-architect/` |
| GitHub Copilot | `.github/skills/senior-architect/` | — |
| Codex CLI | `.agents/skills/senior-architect/` | `~/.codex/skills/senior-architect/` |

### Optional: Interactive C4 HTML Diagrams

To compile interactive C4 diagrams in the `archify` module, install [Archify](https://github.com/tt-a1i/archify):

```bash
npx skills add tt-a1i/archify -g
```

If Archify is not installed, the skill automatically generates a structured C4 blueprint ready to compile later.

---

## Example Prompts

- **Full audit**: *"Act as a senior architect and run a full architecture, trade-offs, OWASP security, and cloud inventory review of this repository."*
- **Single module (OWASP)**: *"Run only the OWASP security and STRIDE threat model module on `services/payments` and `services/orders`."*
- **Single module (C4 + Archify)**: *"Document the As-Is C4 architecture (L1–L3) for these three repos and generate interactive Archify C4 diagrams."*
- **Single module (Cloud Inventory — Offline)**: *"Build the cloud infrastructure inventory from our Terraform files in `infra/` without connecting to AWS."*
- **Single module (Trade-offs & ADRs)**: *"Analyze the architectural trade-offs of our current event pipeline and draft ADRs for the top risks."*

---

## Repository Structure

```text
vitruvius/
├── README.md
├── LICENSE
└── skills/
    └── senior-architect/
        ├── SKILL.md
        ├── references/
        │   ├── archify-c4-workflow.md
        │   ├── c4-architecture-guide.md
        │   ├── cloud-inventory-guide.md
        │   ├── owasp-security-checklist.md
        │   └── tradeoffs-adr-framework.md
        └── assets/
            └── cloud-inventory-template.md
```

---

## License

Apache-2.0 — see [LICENSE](./LICENSE).
