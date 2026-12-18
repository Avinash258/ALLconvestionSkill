# Example review excerpt

## Summary

The suite runs on `@playwright/test` with ~40 specs. Auth and happy-path coverage exist, but most locators live in specs and `waitForTimeout` appears in checkout flows. Overall maturity ~2.4/5. Highest leverage: extract POM + kill sleeps; then add `storageState`.

## Maturity score (sample)

| Dimension | Score | Notes |
|-----------|-------|-------|
| Structure / POM | 1 | Almost no pages |
| Locators | 2 | Many `#id` and xpath |
| Fixtures & reuse | 2 | Default fixtures only |
| Waits & stability | 1 | 9× `waitForTimeout` |
| API & hybrid | 3 | Some `request` helpers |
| Config & env | 3 | `baseURL` set |
| Data & isolation | 2 | Shared `demo` user |
| CI & reporting | 3 | PR job; no traces uploaded |
| Types & quality | 4 | TS strict-ish |
| Security & hygiene | 4 | Secrets in CI |
| **Overall** | **2.5** | |

## Gaps (sample)

| ID | Severity | Dimension | Gap | Evidence | Recommendation |
|----|----------|-----------|-----|----------|----------------|
| G1 | P1 | Waits | Fixed sleeps in checkout | `tests/checkout.spec.ts` | Replace with `expect` / response waits |
| G2 | P1 | Structure | Selector soup | `tests/*.spec.ts` | Extract pages via unstructured-to-pom skill |
| G3 | P2 | Fixtures | Login duplicated | 6 files `beforeEach` | `storageState` |

## Improvement backlog (sample)

1. **[P1]** Remove `waitForTimeout` in checkout — effort: S  
2. **[P1]** Introduce Login/Checkout pages + fixtures — effort: M — skill: `playwright-unstructured-to-pom-ts`  
3. **[P1]** Re-harvest brittle xpath — effort: M — skill: `playwright-locator-harvester`  
4. **[P2]** Upload traces on CI failure — effort: S  
