# Application Modernization Framework

A reusable set of **Copilot agents, skills, and instructions** that take a legacy
application from *source code* → *complete traceable inventory* → *modernized app
on a target stack of your choice* → *Azure deployment* — without losing any
behavior along the way.

The framework is **application-agnostic and target-agnostic**: the same agents
work on any legacy app, and the *target* technology (e.g. .NET 10 + React, or
Java Spring Boot + Angular) is supplied by a **pluggable target profile**, not
hardcoded.

---

## Who should use this, and what to read first

| If you are… | You want to… | Start with |
|---|---|---|
| **App owner / architect / PM** | Understand what the app does and the modernization plan | Run the **`legacy-assessment`** agent, then read `assessment/overview.md` |
| **Modernization engineer** | Rebuild the app on the target stack | Run the **`code-modernization`** agent |
| **Cloud / DevOps engineer** | Host the modern app on Azure | Run the **`azure-deployment`** agent |
| **QA / delivery lead** | Prove nothing was dropped | The **`modernization-parity-check`** skill (parity matrix + gates) |
| **Framework maintainer** | Add support for a new target stack | The **`target-profile-authoring`** skill |
| **Presales / consultant** | Produce a customer report or deck | The **`modernization-architect`** + **`modernization-deck-builder`** agents |

Everyone should skim
[.github/instructions/modernization.instructions.md](.github/instructions/modernization.instructions.md)
— the shared conventions (IDs, folder layout, parity lifecycle, target-profile
contract) that all the agents follow.

---

## Core idea: the target profile

The **legacy assessment is general-purpose** — it inventories *any* app the same
way. The **target stack is chosen per project** and recorded in
`assessment/target-profile.yaml`. A target profile is provided by a
*target-modernization skill*:

- **Reference profile:** `dotnet10-react` → .NET 10 Web API + React/TypeScript/Tailwind
  (the `dotnet10-react-modernization` skill).
- **Add your own:** use the `target-profile-authoring` skill to create e.g.
  `springboot-angular`, `node-react`, `fastapi-vue` — **without changing any agent**.

Because the agents read the profile, the framework "applies to many projects and
many targets" out of the box.

---

## End-to-end workflow

```mermaid
flowchart LR
    A[Legacy source] -->|legacy-assessment agent| B[assessment/ inventory + target-profile.yaml]
    B -->|code-modernization agent| C[App.Modern/ on the target stack]
    B -->|azure-deployment agent| D[Azure infra + hosting]
    C --> E[parity matrix kept green]
    D --> E
    E --> F[Verified — nothing lost]
```

### 1. Assess the legacy app
Run the **`legacy-assessment`** agent on your legacy source root. It:
- Asks which **target profile** to use (writes `assessment/target-profile.yaml`),
  or lets you assess first with `profile_id: tbd`.
- Extracts five inventories with stable IDs — **features (`FEAT`)**, **domain
  entities (`ENT`)**, **data objects (`DO`)**, **business rules (`BR`)**,
  **integrations (`INT`)** — as Markdown + YAML.
- Produces an executive `overview.md`, a current→target `architecture.md`, and a
  `dependency-mapping.md`.
- Seeds the **parity matrix** (every item at `NotStarted`).

### 2. Modernize the code
Run the **`code-modernization`** agent with the features to port (or `all`). It
reads `target-profile.yaml`, follows that profile's target skill for mapping
rules/scaffolding, builds the app into one consolidated `<App>.Modern/` folder,
writes parity tests, and advances each item to `Verified`.

### 3. Deploy to Azure
Run the **`azure-deployment`** agent to map each `INT-###` to an Azure service,
generate Bicep + azd config, and update the azure-track parity items.

### 4. Verify parity
The **`modernization-parity-check`** skill keeps the traceability matrix green.
The program is **complete only when every `FEAT/ENT/DO/BR/INT` item is
`Verified`** with a passing parity test.

---

## What gets generated

All output lands under a top-level `assessment/` folder (created on first run):

```
assessment/
  target-profile.yaml        # the selected target stack for this project
  overview.md  architecture.md  dependency-mapping.md
  business-logic.md  data-objects.md  domain-entities.md  features.md  integrations.md
  registry/                  # machine-readable YAML (source of truth)
  parity/                    # traceability matrix + tests
  diagrams/                  # ER, context, architecture (Mermaid)
```

The modern app is built into a single co-located folder: `<App>.Modern/`
(backend + frontend + tests as siblings). The legacy source is **never modified**
— it is the read-only behavioral oracle.

---

## Repository layout

```
.github/
  instructions/
    modernization.instructions.md      # shared conventions (read this first)
  agents/
    legacy-assessment.agent.md         # inventory the legacy app
    code-modernization.agent.md        # build the modern app (Track 1)
    azure-deployment.agent.md          # host on Azure (Track 2)
    modernization-architect.agent.md   # CAST-based analysis report
    modernization-deck-builder.agent.md# customer decision deck
  skills/
    legacy-code-assessment/            # how to extract the 5 inventories
    dotnet10-react-modernization/      # REFERENCE target profile
    target-profile-authoring/          # author NEW target profiles
    azure-target-deployment/           # Azure landing patterns
    modernization-parity-check/        # traceability matrix + parity tests
    frontend-design/  pptx/            # supporting skills
```

---

## Add a new target stack

1. Open the **`target-profile-authoring`** skill.
2. Author `.github/skills/<your-stack>-modernization/SKILL.md` from its template,
   filling the **target-profile declaration** (tiers, component library, output
   layout, integration targets, parity tooling) and the legacy→modern mapping rules.
3. Drop a `target-profile.yaml` pointing at it into a project's `assessment/`.
4. Run `code-modernization` — **no agent or instruction edits needed.**

---

## Conventions you should know

- **Stable IDs** never change once assigned (`FEAT-001`, `ENT-003`, …).
- **YAML is the source of truth**; Markdown mirrors are regenerated from it.
- **No phantom progress** — an item is `Implemented` only when its code builds on
  disk, and `Verified` only when its named parity test passes for real.
- **One consolidated `<App>.Modern/` folder**; the legacy tree stays untouched.
