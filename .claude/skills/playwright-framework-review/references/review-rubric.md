# Review rubric (0–5)

## Structure / POM

| Score | Criteria |
|-------|----------|
| 0 | Locators only in specs; no pages |
| 1 | Ad hoc helpers; inconsistent |
| 2 | Some pages; many specs still inline |
| 3 | POM for main flows; gaps remain |
| 4 | Clear pages/components; thin specs |
| 5 | UI/API/hybrid split + flows + consistent naming |

## Locators

| Score | Criteria |
|-------|----------|
| 0 | Mostly xpath/position CSS |
| 1 | Deep CSS chains common |
| 2 | Mix of test-id and brittle |
| 3 | Mostly test-id/css; little role usage |
| 4 | Role/label/test-id preferred |
| 5 | Harvester-level discipline; scoped tables/dialogs |

## Fixtures & reuse

| Score | Criteria |
|-------|----------|
| 0 | No fixtures; duplicated setup everywhere |
| 2 | `beforeEach` copy-paste |
| 3 | Some custom fixtures |
| 4 | Pages/api injected; storageState for auth |
| 5 | Lean fixtures + documented roles/projects |

## Waits & stability

| Score | Criteria |
|-------|----------|
| 0 | Widespread `waitForTimeout` / sleeps |
| 2 | Occasional sleeps; race-prone clicks |
| 3 | Mostly expect; some weak waits |
| 4 | Event/URL/response waits; rare flake hotspots |
| 5 | Isolation + traces on retry; known flakes ticketed |

## API & hybrid

| Score | Criteria |
|-------|----------|
| 0 | N/A with no API — score N/A and exclude from average **or** 3 if UI-only by design (state in notes) |
| 1 | Raw `request` soup in UI tests |
| 3 | Some helpers |
| 4 | `api/` clients; hybrid folder |
| 5 | Clear mock vs real; shared auth story |

## Config & env

| Score | Criteria |
|-------|----------|
| 0 | URLs/secrets hardcoded |
| 2 | Partial env |
| 3 | `baseURL` + basic use options |
| 4 | Trace/screenshot/video sensible; env documented |
| 5 | Projects/grep/shards ready; `.env.example` |

## Data & isolation

| Score | Criteria |
|-------|----------|
| 0 | Shared static users collide in parallel |
| 2 | Some unique data |
| 4 | Worker-safe data; cleanup strategy |
| 5 | Deterministic factories + safe teardown |

## CI & reporting

| Score | Criteria |
|-------|----------|
| 0 | No CI or always flaky red |
| 2 | Single job, no artifacts |
| 3 | Runs on PR |
| 4 | Retries + HTML/trace upload |
| 5 | Sharding + stable gates + blob report optional |

## Types & quality

| Score | Criteria |
|-------|----------|
| 0 | Broken TS / any everywhere |
| 2 | JS only |
| 3 | TS with loose types |
| 4 | Consistent types on pages/api |
| 5 | Lint/tsc in CI on test package |

## Security & hygiene

| Score | Criteria |
|-------|----------|
| 0 | Credentials committed |
| 2 | `.auth` not ignored / tokens in fixtures |
| 4 | Secrets via CI/env; auth artifacts ignored |
| 5 | Prod URL guards; least-privilege tokens |

**Overall** = average of scored dimensions (skip N/A API only when UI-only and noted).
