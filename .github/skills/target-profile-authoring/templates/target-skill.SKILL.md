---
name: <profile-id>-modernization
description: "Transform legacy <legacy stack> code into a <target backend> backend and a <target frontend> frontend, feature by feature, driven by the legacy assessment registry and keeping the parity matrix updated. Provides the legacy→modern mapping rules, project scaffolding, and per-item modernization workflow. Use when building/porting the modern app on this target. NOT for inventorying the legacy app (use legacy-code-assessment) or infra (use azure-target-deployment)."
---

# <Target> modernization

Port the legacy app to **<target backend>** backend and **<target frontend>**
frontend — one assessment item at a time, advancing the parity matrix as you go.
This skill is a **target profile** (`<profile-id>`): an implementation of the
target-profile contract that the modernization agents read. Adding it required no
agent change.

Read `.github/instructions/modernization.instructions.md` for the target-profile
contract, ID scheme, and parity lifecycle. Consume the assessment registry
(`assessment/registry/*.yaml`) as the spec; treat the legacy source as the
behavioral oracle.

## Target profile declaration (`<profile-id>`)

A project selects this profile by writing `assessment/target-profile.yaml` with
`profile_id: <profile-id>` and `skill: <profile-id>-modernization`.

| Contract field | Value |
|---|---|
| `tiers.frontend` | <e.g. Angular + Angular Material> |
| `tiers.backend` | <e.g. Spring Boot 3 (Java 21) + Spring Data JPA> |
| `tiers.auth` | <e.g. Microsoft Entra ID (OIDC)> |
| `tiers.data` | <e.g. Azure SQL / PostgreSQL — dialect preserved> |
| `tiers.hosting` | <e.g. Azure Container Apps> |
| `component_library` | <e.g. Angular Material> (overridable) |
| `output_layout` | `<backend-dir>/` + `<frontend-dir>/` + `tests/` under `<App>.Modern/` |
| `integration_targets` | auth→…, email→…, scheduler→…, reporting→…, webservice→…, filesystem→…, cache→… |
| `parity_tooling` | feature→…, business_rule→…, data_object→…, entity→…, integration→… |

## Solution layout (target)

The whole modern app lives in **one consolidated folder** named `<App>.Modern`.
Backend, frontend, and tests are siblings under it — never split across the
workspace root (see the instructions file → "Modern application output layout").

```
<App>.Modern/
  <backend-dir>/        # <target backend> host
  <frontend-dir>/       # <target frontend>
  tests/                # <backend tests> + <e2e tests>
```

All `modern_artifact` paths recorded in the parity matrix are workspace-relative
and begin with `<App>.Modern/`.

## Mapping rules

### Backend

| Legacy | Target (<backend>) |
|---|---|
| <legacy ORM> | <target ORM> (preserve table/column names + keys, see `ENT` records) |
| <legacy service/BLL> | <target service layer> (ports of `BR` records) |
| <legacy controllers> | <target endpoints> grouped by feature area |
| <legacy DTOs/mappers> | <target DTOs + mapping> (see `DO` records) |
| <legacy validation> | <target validation> (mirror server + client) |
| <legacy auth> | <target auth> (see `INT` auth + authz `BR`s) |
| <legacy logging> | <target logging/telemetry> |
| <legacy jobs/reports> | <target jobs/reports> (see `INT`) |

### Frontend

| Legacy | Target (<frontend>) |
|---|---|
| <legacy views> | route + page component per feature |
| <legacy grids> | <target data table> |
| <legacy forms> | <target forms + validation> (see `FEAT` scenarios) |
| <legacy data calls> | <target data fetching> |
| <legacy modals/toasts> | <target dialogs/notifications> |
| <legacy styling> | <target styling> |

## Use <target> idioms

_List the modern-platform idioms to prefer over straight-across ports, and why._

## Migration risks (breaking changes)

_List behavior that changes versus the legacy stack — serialization, email, auth,
hosting/shutdown, date/time, sorting — mapped to the `INT-###` they affect._

## Per-item workflow & Definition of Done

Follow the same per-feature workflow the agents expect: set `InProgress`; port
backend (entities/DTOs/handlers/validators/endpoints); build the frontend feature
folder; author `Parity_<ID>_<name>` tests; build + run tests; on green set
`modern_artifact` + `parity_test` and advance to `Verified`. A feature is done
only when backend + frontend + passing parity test are all on disk and behavior
matches the legacy app.

## Resources

- `reference/project-scaffold.md` — how to scaffold `<App>.Modern/` for this stack.
- `reference/mapping-cookbook.md` — worked legacy→modern examples per tier.
