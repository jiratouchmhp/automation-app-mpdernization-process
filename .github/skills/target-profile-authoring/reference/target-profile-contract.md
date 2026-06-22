# Target profile contract — full specification

A **target profile** is a target-modernization skill plus a per-project
`assessment/target-profile.yaml` that selects it. The contract below is what
makes the modernization agents target-agnostic: as long as a skill fulfils it,
the `legacy-assessment`, `code-modernization`, and `azure-deployment` agents work
against it without modification.

Authoritative schema:
`legacy-code-assessment/schemas/target-profile.schema.json`.

## 1. Declaration (in the skill's SKILL.md)

Every target-modernization skill declares a table with these fields:

| Field | Required | Notes |
|---|---|---|
| `profile_id` | yes | lowercase, kebab-case, stable (e.g. `springboot-angular`). Used in `target-profile.yaml`. |
| `skill` | yes | the skill's own `name`. |
| `tiers.frontend` | yes | e.g. "Angular + Angular Material". |
| `tiers.backend` | yes | e.g. "Spring Boot 3 (Java 21) + Spring Data JPA". |
| `tiers.auth` | yes | e.g. "Microsoft Entra ID (OIDC)" or "Keycloak". |
| `tiers.data` | yes | e.g. "Azure SQL" / "PostgreSQL". Preserve the legacy dialect where possible. |
| `tiers.hosting` | yes | e.g. "Azure Container Apps". The `azure-deployment` track maps this. |
| `component_library` | yes | UI library for the frontend tier; overridable by the user. |
| `output_layout` | yes | the folder/naming convention under `<App>.Modern/`. |
| `integration_targets` | yes | map: integration `type` → modern replacement hint. |
| `parity_tooling` | yes | map: assessed item `type` → test framework. |

### `integration_targets` keys

Match the integration `type` enum from
`legacy-code-assessment/schemas/integrations.schema.json`:
`auth`, `email`, `scheduler`, `reporting`, `webservice`, `filesystem`, `cache`,
`other`. The legacy assessment fills each `INT-###` record's `target_hint` from
this map.

### `parity_tooling` keys

Keyed by assessed item type so `modernization-parity-check` can pick a runner
without assuming a stack: `feature`, `business_rule`, `data_object`, `entity`,
`integration`. Example (reference profile): `feature` → Playwright / xUnit +
WebApplicationFactory; `business_rule`/`entity`/`data_object` → xUnit;
`integration` → xUnit integration.

## 2. Mapping rules

A legacy→modern table per tier. Each row maps a legacy construct to its modern
equivalent and, where useful, references the assessment IDs it consumes:

- **Backend** — ORM/data access, service/business layer, controllers/endpoints,
  DTOs/mappers, validation, auth, logging, background jobs.
- **Frontend** — pages/routing, tables/grids, forms/validation, data fetching,
  modals/notifications, state, styling.

## 3. Idioms

The modern-platform idioms to prefer over a straight-across port (the reason for
choosing this target), ideally with zero/low-cost wins called out.

## 4. Breaking-change / migration risks

Behavior that changes versus the legacy stack — serialization, email/address
parsing, auth, hosting/shutdown, date/time, culture/sorting — mapped to the
`INT-###` records they affect.

## 5. Scaffolding

A `reference/project-scaffold.md` describing how to create the consolidated
`<App>.Modern/` folder for this stack: the backend project, the frontend project,
the tests project, and any solution/SDK pin files — all **inside** `<App>.Modern/`,
with the backend, frontend, and tests as siblings (per the instructions file's
"Modern application output layout").

## Invariants (true for every profile)

- One consolidated `<App>.Modern/` folder; backend, frontend, tests are siblings.
- The legacy source tree is never modified; it is the read-only oracle.
- `modern_artifact` paths are workspace-relative and begin with `<App>.Modern/`.
- The five assessment inventories (`ENT/DO/BR/FEAT/INT`) and the parity lifecycle
  are unchanged — only the *target* differs between profiles.
