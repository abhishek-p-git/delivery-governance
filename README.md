<div align="center">

# Delivery Governance Platform

**A spec-driven blueprint for replacing a spreadsheet-run delivery dashboard with a governed web platform.**

Phase-gate checklists for PMs, approvals for Delivery Managers and rule-based RAG health for leadership, specified end to end and ready for an AI coding agent to build.

![Spec Kit](https://img.shields.io/badge/GitHub-Spec%20Kit-181717?logo=github)
![Status](https://img.shields.io/badge/spec-ready%20for%20%2Fspeckit.clarify-blue)
![User stories](https://img.shields.io/badge/user%20stories-12-8A2BE2)
![Controls](https://img.shields.io/badge/controls-136-orange)
![Test cases](https://img.shields.io/badge/worked%20test%20cases-24-success)

</div>

---

## Table of contents

- [Why this exists](#why-this-exists)
- [What the platform does](#what-the-platform-does)
- [What's in this repository](#whats-in-this-repository)
- [Quick start with Spec Kit](#quick-start-with-spec-kit)
- [ADLC design artefacts](#adlc-design-artefacts)
- [Key decisions](#key-decisions)
- [Glossary](#glossary)

---

## Why this exists

The organisation runs **about 160 engagements across about 60 customers**, with roughly **8 Delivery Managers and 50 Project Managers**. Delivery health lives in one Excel workbook with a tab per DM. Leadership cannot see in under a minute which customers are at risk, why, or what is being done about it.

A working prototype proved the approach. This repository turns that prototype into a **production-grade specification**, and the app becomes the system of record after a one-time workbook import.

## What the platform does

```mermaid
flowchart LR
    PM[Project Manager] -->|completes phase checklist| G{Phase gate}
    G -->|submit| DM[Delivery Manager]
    DM -->|approve / reject| G
    G --> R[Rule-based RAG engine]
    REG[Risks · Issues · Dependencies · Actions] --> R
    BL[Baseline & change control] --> R
    R --> L[Leadership dashboard<br/>customer → engagement → cause]
    XL[(2026 workbook)] -.one-time import.-> DB[(System of record)]
    DB --> R
```

| Priority | User story |
|---|---|
| **P1** | Leadership sees customer health and drills down to the cause |
| **P1** | PM completes a phase or stage checklist |
| **P1** | DM reviews and approves or rejects a gate |
| **P1** | Engagement master data maintained in the app |
| P2 | Project health and detail view |
| P2 | Risk, issue, dependency and action register |
| P2 | Baseline and change control |
| P2 | Monthly steady-state reviews and periodic status updates |
| P2 | One-time migration from the 2026 Delivery Dashboard workbook |
| P3 | Audit trail and exports |
| P3 | PMO administration |
| P3 | Notifications and reminders |

**MVP** = user stories 1–4 plus the foundation.

## What's in this repository

```
specs/001-delivery-governance-platform/
├── spec.md                  # Feature spec: 12 user stories, FR/NFR, success criteria
├── business-rules.md        # Classification, lifecycle, gating, RAG rules, thresholds, 24 worked test cases
├── control-catalog.md       # Control sets: Project (83), Managed Capacity (18), Managed Service (18), Managed Staffing (17)
├── data-model.md            # Entities, fields, append-only tables, indexes, validation
├── ux-spec.md               # Screens, navigation, components, states, accessibility
├── import-spec.md           # Workbook migration: tab detection, column mapping, quirks, expected counts
├── contracts/api.md         # Stack-neutral REST contract, including the shared Health object
├── plan-input.md            # Constraints, stack decisions, permission matrix, test strategy, slices, cut-over
├── quickstart.md            # End-to-end acceptance walkthrough with reference data
└── checklists/requirements.md   # Spec quality checklist

adlc/                         # Code Studio ADLC workspace (methodology v4.1.0)
├── project.json
├── stages/
│   ├── 00-project-intake/    # Source documents, including constitution.md
│   ├── plan/                 # Requirements and flow
│   ├── design/               # HLD, solution blueprint, data architecture, QA strategy, UI design
│   └── develop/              # Product backlog (product-backlog.json)
├── workflows/                # Workflow activations and instances
└── cs-dashboard/             # Static HTML dashboards for browsing the workspace
```

| Document | Read it when you need to know… |
|---|---|
| [`spec.md`](specs/001-delivery-governance-platform/spec.md) | *What* is being built and how success is measured |
| [`business-rules.md`](specs/001-delivery-governance-platform/business-rules.md) | Exactly how RAG, gating and lifecycle behave |
| [`control-catalog.md`](specs/001-delivery-governance-platform/control-catalog.md) | Every checklist question per engagement type |
| [`data-model.md`](specs/001-delivery-governance-platform/data-model.md) | Entities, fields and audit tables |
| [`ux-spec.md`](specs/001-delivery-governance-platform/ux-spec.md) | Screen-by-screen behaviour and accessibility |
| [`import-spec.md`](specs/001-delivery-governance-platform/import-spec.md) | How the Excel workbook maps into the app |
| [`contracts/api.md`](specs/001-delivery-governance-platform/contracts/api.md) | REST endpoints and payloads |
| [`plan-input.md`](specs/001-delivery-governance-platform/plan-input.md) | Constraints, permissions, slices and cut-over |
| [`quickstart.md`](specs/001-delivery-governance-platform/quickstart.md) | How to prove the finished app works |

## Quick start with Spec Kit

**Prerequisites:** [`uv`](https://docs.astral.sh/uv/), Git, and an AI coding agent supported by [GitHub Spec Kit](https://github.com/github/spec-kit) (Claude Code, Copilot, Cursor, Gemini CLI and others).

**1. Initialise a project**

```bash
uvx --from git+https://github.com/github/spec-kit.git specify init delivery-governance --ai <your-agent>
```

Or run `specify init --here` inside an existing repository.

**2. Install the constitution.** Copy [`constitution.md`](adlc/stages/00-project-intake/sources/uploads/documents/constitution.md) over `.specify/memory/constitution.md`, or run `/speckit.constitution` and paste its content.

**3. Create the feature.** Run `/speckit.specify` with the **Input** line from `spec.md`. Then replace the generated `specs/001-…/spec.md` with this repository's `spec.md` and copy the companion files into the same folder. Keep the folder name `001-delivery-governance-platform`, or rename it everywhere.

**4. Clarify.** Run `/speckit.clarify` to resolve the five open questions. Defaults are provided.

**5. Plan.** Run `/speckit.plan` with this prompt:

> *Use plan-input.md for constraints, the permission matrix, testing strategy, delivery slices and cut-over. Choose the stack per section 2 and record the rationale in research.md. Treat business-rules.md, control-catalog.md, data-model.md, ux-spec.md, import-spec.md and contracts/api.md as binding.*

**6. Generate tasks.** Run `/speckit.tasks`. Tasks are generated per user story.

**7. Check consistency (optional).** Run `/speckit.analyze` across spec, plan and tasks.

**8. Build and verify.** Run `/speckit.implement`, then validate with `quickstart.md`.

> 💡 **Tip:** if your agent struggles with the size, implement by slice (`plan-input.md` §6). Run `/speckit.tasks` and `/speckit.implement` once per user-story phase.

## ADLC design artefacts

The `adlc/` folder carries the same product through the Code Studio ADLC methodology (v4.1.0):

| Stage | Artefact |
|---|---|
| Intake | Source documents and routing (`stages/00-project-intake/`) |
| Plan | [Requirements and flow](adlc/stages/plan/requirements-and-flow/requirements-and-flow.md) |
| Design | [High-level design](adlc/stages/design/architecture-hld/high-level-design.md) · [Solution blueprint](adlc/stages/design/solution/solution.md) · [Data architecture](adlc/stages/design/data-architecture/data-architecture.md) · [QA strategy](adlc/stages/design/qa-strategy/qa-strategy.md) · [UI design](adlc/stages/design/ui-design/DESIGN.md) |
| Develop | [Product backlog](adlc/stages/develop/product-backlog/product-backlog.json): epics, features, stories and tasks |

**Browse the dashboards.** The pages in `adlc/cs-dashboard/` are static. Serve the `adlc/` folder and open them in a browser:

```bash
cd adlc
python -m http.server 8080
```

Then open **http://localhost:8080/cs-dashboard/workflow-dashboard.html**.

## Key decisions

- **Four engagement types**, each with its own control set: Project, Managed Capacity, Managed Service and Managed Staffing. Steady-state stages are monthly reviews.
- **N/A answers** are allowed on non-critical controls with a justification, and on critical controls only where they are flagged as N/A-eligible.
- **Health is rule-based**, never based on checklist completion. Every Red or Amber links to its cause.
- **Contract and SOW end dates never drive RAG** or leadership highlights. They are shown on the project page for information only.
- **The app becomes the source of record** after a one-time import. Import can be disabled after cut-over.
- **The stack is left open.** Constraints and evaluation criteria are in `plan-input.md`.

## Glossary

| Term | Meaning |
|---|---|
| **Engagement / Project** | One SOW-level unit of delivery for one customer |
| **Phase / Stage** | A gate in the lifecycle. Projects have Phases 0–6, other types have Stages 1–3 |
| **Control** | A Yes/No question in a phase checklist. Critical controls cannot pass without a DM-authorised exception |
| **Deviation** | The record created when a control is answered *No* |
| **Register item** | A risk, issue, dependency or action logged on a project |
| **RAG** | Red / Amber / Green health computed by rules |
| **Approved baseline** | The original baseline plus approved change requests |
