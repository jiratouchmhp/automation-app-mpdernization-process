---
description: Shared conventions for the legacy-assessment, code-modernization, and azure-deployment agents — target-profile contract, artifact ID scheme, output folder layout, and parity rules. Applies whenever working inside the assessment/ folder or generating modernization/Azure artifacts.
applyTo: "assessment/**,**/*.parity.yaml,**/*.assessment.yaml"
---

# Modernization program conventions

These rules are shared by all three modernization agents
(`legacy-assessment`, `code-modernization`, `azure-deployment`) and the
modernization skills. They make the assessment artifacts, the parity registry,
and the two modernization tracks consistent and machine-mergeable.

The framework is **application-agnostic _and_ target-agnostic**. TravelRequest /
HDWA.SAF.STMS (Staff Travel Management System) is the reference application used
in examples, and **.NET 10 + React** is the reference *target* (the
`dotnet10-react-modernization` skill). Neither is hardcoded: no agent or skill
may hardcode app names, customer names, entity names, scores, or a specific
target technology. The **target stack is selected per project** and supplied by
an **active target profile** (see below), so the same agents and the legacy
assessment apply to any project and any target.

## Target profile (pluggable)

The target stack is **not** fixed in these instructions. It is declared by a
**target-modernization skill** (the reference one is
`dotnet10-react-modernization`; author more with the
`target-profile-authoring` skill) and selected per project in
`assessment/target-profile.yaml`. Agents and skills read that file to learn the
target; they never assume a specific stack.

A target profile **must** declare these fields (the contract every target skill
fulfils):

| Field | Meaning |
|---|---|
| `profile_id` | stable id of the target skill, e.g. `dotnet10-react` |
| `skill` | the target-modernization skill that owns the mapping rules |
| `tiers.frontend` / `tiers.backend` / `tiers.auth` / `tiers.data` / `tiers.hosting` | the target technology per tier |
| `component_library` | UI component library for the frontend tier (overridable) |
| `output_layout` | the modern app folder/naming convention (see below) |
| `integration_targets` | map of integration `type` → modern replacement hint (auth, email, scheduler, reporting, cache, filesystem, …) |
| `parity_tooling` | the test frameworks used for parity tests per item type |

**Reference profile (`dotnet10-react`).** For convenience the reference target —
React (TypeScript) + Tailwind frontend (component library **shadcn/ui**), **.NET
10 Web API** (minimal/controller APIs) + EF Core backend, Microsoft Entra ID
auth, Azure SQL data, Azure hosting — is fully specified in the
`dotnet10-react-modernization` skill. When a project's
`assessment/target-profile.yaml` is absent, agents ask the user which profile to
use and may default to `dotnet10-react`; they never silently assume it.

The selected target-modernization skill owns the detailed legacy→modern mapping
rules, idioms, and breaking-change guidance. These instructions own only the
cross-cutting conventions (IDs, folder layout, tracks, parity lifecycle) that are
the same regardless of target.

## Output folder layout

All generated artifacts live under a top-level `assessment/` folder at the
workspace root. Agents create this on first run; it does not exist until then.

```
assessment/
  target-profile.yaml        # selected target profile + per-project overrides
  overview.md                architecture.md         dependency-mapping.md
  business-logic.md          data-objects.md         domain-entities.md
  features.md                integrations.md
  registry/
    business-rules.yaml      data-objects.yaml        domain-entities.yaml
    features.yaml            integrations.yaml        dependencies.yaml
  parity/
    parity-matrix.md         parity-matrix.yaml       parity-tests.md
  diagrams/
    er-diagram.md            context-diagram.md
    architecture-current.md  architecture-target.md
```

`target-profile.yaml` records the **active target profile** for the project (the
selected target-modernization skill plus per-project overrides such as the app
name, component library, and hosting). It is written once early in the
assessment run and read by every downstream agent and skill so none of them
assume a target. Diagram files are Markdown (`.md`) with the diagram in a fenced
` ```mermaid ` block — never the raw `.mmd` extension.

Markdown files are the human-readable review surface. YAML files in `registry/`
and `parity/` are the machine-readable source of truth that the parity check and
both modernization tracks read and update. When the two disagree, the YAML wins;
regenerate the Markdown from YAML.

`overview.md` must **open with an executive summary** written for a C-level
reader / application owner (what the app is, who uses it, the business
capabilities, current vs target stack at a glance, modernization approach, and a
risk/effort read-out) **before** any deep-dive into counts, module maps, or
specific files.

Two planning artifacts sit alongside the five inventories:

- `architecture.md` (+ `diagrams/architecture-current.md` and
  `architecture-target.md`) — the **current** architecture and the **target**
  architecture the program is moving to, plus the cross-cutting concern shifts.
- `dependency-mapping.md` (+ `registry/dependencies.yaml`) — every legacy
  third-party package / framework dependency mapped to its modern replacement on
  the **active target profile**.

These two are **planning context, not parity items** — they are *not* seeded
into `parity-matrix.yaml` (the parity bijection stays over `FEAT/ENT/DO/BR/INT`
only). Their job is to orient the reader and the two modernization tracks before
any code is written.

## Modern application output layout (profile-defined)

The modernized application is built into a **single consolidated top-level
folder** — the backend and frontend live **together** under one parent, never
split across the workspace root. The folder is named `<App>.Modern` (the
reference application uses **`TravelRequest.Modern`**). Agents create it on first
scaffold; it does not exist until then.

The **internal shape** of that folder (project files, sub-folders, tooling) is
declared by the active target profile's `output_layout`. The example below is
the **reference `dotnet10-react` profile's** layout — a different profile (e.g.
a JVM or Node target) declares its own equivalent.

```
<App>.Modern/                 # one folder holds the whole modern app (every profile)
  # — reference dotnet10-react profile shape —
  <App>.Modern.slnx           # solution file (lives inside the folder)
  global.json                 # pins the backend SDK + test runner (inside the folder)
  api/                        # backend host (.NET 10 Web API in the reference profile)
    Endpoints/  Application/  Domain/  Infrastructure/  Validation/  Contracts/
  web/                        # frontend (React + Vite + TypeScript + Tailwind + shadcn/ui)
    src/features/<feat>/  src/components/ui/  src/lib/api/
  tests/
    Api.Tests/                # backend unit + integration tests
    web-e2e/                  # frontend E2E tests
```

Rules (apply to **every** profile):

- **One folder, co-located.** The backend, frontend, and tests directories are
  always siblings under `<App>.Modern/`. Do **not** scaffold the backend or
  frontend at the workspace root as separate top-level folders.
- The legacy source tree (e.g. `TravelRequest/`) is **never modified** — it is
  the read-only behavioral oracle for parity.
- `modern_artifact` paths in `parity-matrix.yaml` are **relative to the workspace
  root** and always begin with `<App>.Modern/` (e.g.
  `TravelRequest.Modern/api/Domain/Entities/TravelApplication.cs`).

## Artifact ID scheme

Every extracted item gets a stable, unique ID. IDs are never reused or
renumbered once assigned — downstream tracks reference them.

| Prefix | Item | Source |
|---|---|---|
| `FEAT-###` | User-facing feature / scenario | controllers + views + JS screens |
| `ENT-###` | Domain entity (persisted) | `.Model` / `.DAL/Model` / DB tables |
| `DO-###` | Data object / DTO / ViewModel (transport, not persisted) | `ViewModel/` + JSON shapes |
| `BR-###` | Business rule / function logic | BLL managers + validation |
| `INT-###` | Integration / external dependency | auth, email, jobs, reports, web services |
| `DEP-###` | Third-party dependency / library (planning only) | `packages.config`, `PackageReference`, `Web.config` assemblies, `package.json` |

Zero-padded to 3 digits (`FEAT-001`). Cross-references between artifacts use the
ID, e.g. a feature lists the `ENT-###`, `BR-###`, and `INT-###` it touches.
`DEP-###` items live only in `dependencies.yaml` / `dependency-mapping.md`; they
are never seeded into the parity matrix.

## Track tagging

Each modern work item is tagged with the track that owns it:

- `track: code` — owned by `code-modernization` (the app code on the active
  target profile's frontend + backend tiers).
- `track: azure` — owned by `azure-deployment` (infra + hosting tier).
- `track: shared` — needed by both (e.g. the auth contract).

## Parity status lifecycle

Every assessment item has exactly one parity status in `parity-matrix.yaml`:

```
NotStarted → InProgress → Implemented → Verified
```

Rules (enforced by the `modernization-parity-check` skill):

1. The assessment agent writes every item at `NotStarted`.
2. A modernization agent may advance an item to `InProgress` / `Implemented`.
3. An item may only reach **`Verified`** when a named, passing parity test
   exists for it (`parity_test` field is populated and the test is green).
4. The program is **complete** only when every `FEAT/ENT/DO/BR/INT` item is
   `Verified`. Any unmapped legacy item is a coverage failure and blocks sign-off.

### On-disk integrity (no phantom progress)

Status and artifact fields must reflect files that actually exist on disk —
never a planned or intended file.

- **No artifact without a file.** A `modern_artifact` value may only name a path
  that exists on disk *now*. Before writing it, the agent must confirm the file
  is present (e.g. read it / list the directory).
- **No `Implemented` without code.** An item is `Implemented` only when its
  modern code is on disk and the solution **builds** (the profile's backend
  build + frontend typecheck succeed).
- **No `Verified` without a green test.** An item is `Verified` only when its
  named `Parity_<ID>_<name>` test exists on disk **and passes** in a real test
  run (the profile's parity tooling — e.g. backend test runner / E2E runner). A
  test name recorded without a passing run is a violation.
- **Reconcile on every run.** At the start of a modernization run, any entry
  whose `modern_artifact` / `parity_test` file is missing on disk is reset to
  `NotStarted` (or the highest status its on-disk evidence supports) before any
  new work is recorded.

## Authoring rules for agents & skills

- Ground every claim in a concrete legacy file path or an existing report row
  (`reports/Modernization-Analysis-Report_*.md`, `reports/backlog/*.csv`).
- Never invent behavior the legacy code does not show. If unknown, record it as
  an open question in the artifact, not as fact.
- Preserve legacy identifiers verbatim (including misspellings) when citing
  source files; map them to clean modern names in the modern artifact column.
- Do not produce filled analysis output unless an agent is explicitly run; the
  skills and templates are reusable scaffolding.
