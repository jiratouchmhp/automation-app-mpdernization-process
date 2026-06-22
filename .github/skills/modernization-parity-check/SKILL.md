---
name: modernization-parity-check
description: "Guarantee a legacy-to-modern rewrite loses nothing by maintaining a traceability matrix that maps every assessed legacy item (features, entities, data objects, business rules, integrations) to its modern artifact and a passing parity test. Use when seeding a parity baseline from an assessment, updating parity status as modernization proceeds, running a coverage/completeness gate, generating parity tests (using the active target profile's parity_tooling — e.g. xUnit/integration for the .NET 10 API, Playwright for React, schema-equivalence for DTOs), or producing a sign-off report. NOT for extracting the inventory (use legacy-code-assessment) or writing feature code (use the target-modernization skill)."
---

# Modernization parity check

The safety net for the program. It cross-checks the AI's modernization output
against the legacy assessment so nothing is silently dropped. Two mechanisms,
both required:

1. **Traceability matrix** — every `FEAT/ENT/DO/BR/INT` ID mapped to a modern
   artifact, a track, a status, and a named parity test. Markdown for review,
   YAML/JSON as source of truth.
2. **Automated parity tests** — executable checks that the modern behavior
   matches the documented legacy behavior. No item is `Verified` without one.

Read `.github/instructions/modernization.instructions.md` for the ID scheme and
status lifecycle.

## When to use

- Right after `legacy-code-assessment`, to **seed** the matrix (all `NotStarted`).
- During modernization, to **advance** status and attach modern artifacts/tests.
- On demand, to run the **coverage gate** and the **completeness gate**.
- At the end, to produce the **parity sign-off report**.

## Traceability matrix

Source of truth: `assessment/parity/parity-matrix.yaml` (schema in
`schemas/parity-matrix.schema.json`). Markdown mirror:
`assessment/parity/parity-matrix.md`.

Each entry:

| Field | Meaning |
|---|---|
| `id` | the assessed item ID (`FEAT-001`, `ENT-003`, …) |
| `type` | feature / entity / data_object / business_rule / integration |
| `name` | human label (copied from the registry) |
| `legacy_source` | legacy file path(s) the item came from |
| `modern_artifact` | path(s) to the modern code that implements it (empty until built) |
| `track` | `code` \| `azure` \| `shared` |
| `status` | `NotStarted` \| `InProgress` \| `Implemented` \| `Verified` |
| `parity_test` | test id/path that proves equivalence (required for `Verified`) |
| `notes` | deltas, intentional behavior changes, risks |

## Parity test strategy

Pick the test type by item type. The **Tooling** column is filled from the active
target profile's `parity_tooling` (`assessment/target-profile.yaml`); the values
below are the reference `dotnet10-react` profile.

| Item type | Parity test | Tooling (from profile `parity_tooling`) |
|---|---|---|
| `feature` (UI/flow) | E2E asserting the user scenario's Given/When/Then and success criteria | **Playwright** against the React app |
| `feature` (API/endpoint) | integration test asserting endpoint behavior matches documented legacy behavior | **xUnit + WebApplicationFactory** on the .NET 10 API |
| `business_rule` | unit/integration test asserting the rule's when/then, incl. every workflow transition and authz branch | **xUnit** |
| `data_object` | schema/shape-equivalence test (fields, types, nullability) legacy ↔ modern DTO | **xUnit** snapshot / JSON schema assert |
| `entity` | ORM model + migration test: columns, keys, relationships preserved | **xUnit** + EF Core in-memory/SQL |
| `integration` | contract/smoke test against the modern binding (e.g. identity token, email send, blob round-trip) | **xUnit** integration / azure-validate |

Test naming: `Parity_<ID>_<shortname>` (e.g. `Parity_BR_014_TafStatusTransition`).
The `parity_test` field stores this name + file path.

Authoring rules:
- Derive each assertion from the registry record, not from the new code (avoid
  tautological tests that just re-assert what was built).
- For workflow rules, assert **every** legal and illegal transition.
- For authorization rules, assert each role's allowed/denied access.
- Record intentional behavior changes in `notes` and add a test for the *new*
  intended behavior — do not silently weaken the assertion.

## Gates

### Coverage gate (run early and often)
Fails if any registry ID is absent from the matrix, or any matrix entry
references a non-existent ID. Guarantees the matrix is a complete bijection with
the assessment.

### Completeness / sign-off gate (run at the end)
Fails unless **every** entry is `Verified` with a populated, green `parity_test`.
Produces `assessment/parity/parity-tests.md` (the run report) and a sign-off
summary: counts by status, list of any non-`Verified` items, and intentional
deltas from `notes`.

## Procedure

1. **Seed** — read `assessment/registry/*.yaml`; create one matrix entry per ID
   at `NotStarted`, copying name/source and setting `track` (entities/business
   rules/data objects/features default `code`; integrations use their registry
   `track`; auth is `shared`). Run the coverage gate.
2. **Update** — when a modernization agent reports a built artifact, set
   `modern_artifact`, advance status, and (if a test exists) set `parity_test`.
3. **Verify** — only flip to `Verified` after confirming the named parity test
   passes. Never infer `Verified` from "code looks done".
4. **Report** — regenerate `parity-matrix.md` from YAML and, on sign-off, write
   `parity-tests.md` + the gate result.

### Markdown "Live status" section

The `parity-matrix.md` mirror carries a human-facing **Live status** section
(what runs end-to-end today). Keep it **scannable**, never a single free-form
prose blob. Use the four-part structure from `templates/parity-matrix.md`:

1. a one-line status **banner** (date + "what runs" sentence + headline test count);
2. **What runs today** — short bullets grouped by *API / Web / Tests / Data*;
3. **Delivered by area** — a compact table (`Area | Features / IDs | Routes & endpoints | Status`), ~1 row per functional area;
4. **Remaining work** — bullets, each naming what unblocks it / which track owns it.

When regenerating, rewrite this section from the current YAML state rather than
appending to the previous paragraph.

## Resources

- `templates/parity-matrix.md` — Markdown mirror template.
- `templates/parity-tests.md` — sign-off / run report template.
- `schemas/parity-matrix.schema.json` — validate the YAML before reporting.
- `reference/parity-test-patterns.md` — example test skeletons per item type.
