---
name: target-profile-authoring
description: "Author a new target-modernization skill (a 'target profile') so the modernization framework can target any stack — e.g. Java Spring Boot + Angular, Node + Vue, Python FastAPI + React — without changing the agents. Use when asked to add a new modernization target, support a different frontend/backend, or make the legacy assessment apply to a new stack. Defines the target-profile contract every target skill must fulfil and provides a scaffold. NOT for assessing legacy code (use legacy-code-assessment) or porting code on an existing target (use the target skill itself, e.g. dotnet10-react-modernization)."
---

# Target profile authoring

The modernization framework is **target-agnostic**: the legacy assessment, the
parity check, and the agents (`legacy-assessment`, `code-modernization`,
`azure-deployment`) never assume a target stack. The target is supplied by a
**target-modernization skill** (a "target profile") and selected per project in
`assessment/target-profile.yaml`. This skill explains how to author a **new**
target profile so adding a stack needs **no agent or instruction change**.

The reference target profile is `dotnet10-react-modernization` — read it as a
worked example.

## When to use

- The user wants to modernize toward a stack other than .NET 10 + React (e.g.
  Java Spring Boot + Angular, Node/NestJS + React, Python FastAPI + Vue).
- The user says "add a new modernization target / target profile", "support
  <stack>", or "make the assessment apply to <stack>".

## The target-profile contract

Every target-modernization skill MUST declare, near the top of its `SKILL.md`, a
**Target profile declaration** table covering these fields (see
`reference/target-profile-contract.md` for the full spec):

| Field | Meaning |
|---|---|
| `profile_id` | stable short id (e.g. `springboot-angular`) |
| `skill` | the skill's own name |
| `tiers.frontend` / `tiers.backend` / `tiers.auth` / `tiers.data` / `tiers.hosting` | target technology per tier |
| `component_library` | UI component library for the frontend tier |
| `output_layout` | the modern app folder/naming convention under `<App>.Modern/` |
| `integration_targets` | map of integration `type` → modern replacement hint |
| `parity_tooling` | the test frameworks used for parity per item type |

Beyond the declaration, the skill MUST provide:

1. **Mapping rules** — a legacy→modern table per tier (backend + frontend), the
   way `dotnet10-react-modernization` maps LINQ-to-SQL→EF Core, ExtJS→React, etc.
2. **Idioms** — the modern-platform idioms to prefer over straight-across ports.
3. **Breaking-change / migration risks** — behavior changes versus the legacy
   stack to watch for.
4. **Scaffolding** — how to scaffold the consolidated `<App>.Modern/` folder for
   this stack (a `reference/project-scaffold.md`).

## What you do NOT change

Adding a target profile must not touch:

- the agents (`legacy-assessment`, `code-modernization`, `azure-deployment`);
- `.github/instructions/modernization.instructions.md` (the cross-cutting
  conventions — IDs, folder layout, tracks, parity lifecycle — are target-neutral);
- the `legacy-code-assessment`, `modernization-parity-check`, or
  `azure-target-deployment` skills.

Those already read the active profile. If you find yourself needing to edit them
to add a stack, the contract is leaking — fix the profile instead.

## Procedure

1. **Confirm the target stack** with the user: frontend, backend, auth, data,
   hosting, component library, and test tooling.
2. **Create the skill** at `.github/skills/<profile_id>-modernization/SKILL.md`
   from `templates/target-skill.SKILL.md`. Fill the Target profile declaration
   table, the mapping rules, idioms, breaking changes, and scaffolding.
3. **Add scaffolding + cookbook** under the skill's `reference/`
   (`project-scaffold.md`, `mapping-cookbook.md`) the way the reference profile does.
4. **Provide an example `target-profile.yaml`** for the new stack (copy
   `templates/target-profile.yaml` and edit) so users can drop it into
   `assessment/` to select the profile.
5. **Verify decoupling.** Confirm the new skill is self-contained: an agent given
   only `assessment/target-profile.yaml` pointing at it can port a feature without
   any other edit. Grep the framework to ensure no agent/instruction hardcodes the
   new stack.

## Quality bar

- The Target profile declaration table is complete and matches
  `legacy-code-assessment/schemas/target-profile.schema.json`.
- Mapping rules cover both tiers and reference the assessment IDs
  (`ENT/DO/BR/FEAT/INT`) the port consumes.
- The output layout keeps one consolidated `<App>.Modern/` folder with the
  backend, frontend, and tests as siblings (per the instructions file).
- `parity_tooling` names a concrete runner per item type so
  `modernization-parity-check` can author/run tests without assuming a stack.
- No agent or shared instruction needs editing to use the new profile.

## Resources

- `reference/target-profile-contract.md` — the full contract specification.
- `templates/target-skill.SKILL.md` — scaffold for a new target-modernization skill.
- `templates/target-profile.yaml` — example per-project selection file.
