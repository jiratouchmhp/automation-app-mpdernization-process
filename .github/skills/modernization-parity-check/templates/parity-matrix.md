# Parity traceability matrix — {{APP_NAME}}

> Source of truth: `assessment/parity/parity-matrix.yaml`. Regenerate this file
> from the YAML; do not hand-edit. Every legacy assessment ID appears exactly
> once. An item is `Verified` only with a green named parity test.

**Generated:** {{DATE}}

## Live status

> Keep this section scannable — a short banner + grouped bullets + a
> "Delivered by area" table + remaining work. Do **not** let it grow into a
> single free-form prose paragraph. Regenerate from the YAML.

**As of {{DATE}} — {{ONE_LINE_RUN_STATUS}}.** {{WHAT_RUNS_SENTENCE}}
**{{N}} {{TEST_NAMING}} tests pass.**

### What runs today

- **API** — {{api_status}}
- **Web** — {{web_status}}
- **Tests** — {{test_status}}
- **Data** — {{data_status}}

### Delivered by area

| Area | Features / IDs | Routes & endpoints | Status |
|---|---|---|---|
| _Area_ | _FEAT-00x…_ | _routes / endpoints_ | _Verified / Implemented_ |

### Remaining work

- _Item_ — _what unblocks it / which track owns it_

## Status summary

| Status | FEAT | ENT | DO | BR | INT | Total |
|---|---|---|---|---|---|---|
| NotStarted | | | | | | |
| InProgress | | | | | | |
| Implemented | | | | | | |
| Verified | | | | | | |

## Matrix

| ID | Type | Name | Track | Status | Modern artifact | Parity test | Legacy source | Notes |
|---|---|---|---|---|---|---|---|---|
| FEAT-001 | feature | _Name_ | code | NotStarted | — | — | _path_ | — |
| ENT-001 | entity | _Name_ | code | NotStarted | — | — | _path_ | — |
| DO-001 | data_object | _Name_ | code | NotStarted | — | — | _path_ | — |
| BR-001 | business_rule | _Name_ | code | NotStarted | — | — | _path_ | — |
| INT-001 | integration | _Name_ | azure | NotStarted | — | — | _path_ | — |

## Coverage gate

- [ ] Every registry ID has a matrix entry.
- [ ] Every matrix ID exists in the registry.
- [ ] No duplicate IDs.
