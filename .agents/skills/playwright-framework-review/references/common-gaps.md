# Common gaps & recommendations

| Gap | Typical severity | Recommendation | Follow-up skill |
|-----|------------------|----------------|-----------------|
| Selectors inline in every test | P1 | Extract POM; thin specs | `playwright-unstructured-to-pom-ts` |
| Absolute XPath / long CSS | P1 | Re-harvest role/label/test-id | `playwright-locator-harvester` |
| `waitForTimeout` widespread | P0–P1 | Replace with expect/event waits | unstructured-to-pom / manual |
| Login copied in `beforeEach` | P1 | `storageState` + global-setup | unstructured-to-pom |
| Passwords in repo | P0 | Rotate secrets; env/CI only | — |
| No `baseURL` | P2 | Set in config + relative goto | — |
| No traces on failure | P2 | `trace: 'on-first-retry'` | — |
| Parallel collisions | P1 | Unique data per worker | — |
| `request` without API layer | P2 | `api/*Client` | unstructured-to-pom |
| `route` mocks undocumented | P2 | Tag mocked tests; document | — |
| JS in TS monorepo | P2 | Convert on touch / batch | unstructured-to-pom |
| CI without artifacts | P2 | Upload HTML report + traces | — |
| No retries in CI | P2 | `retries: 1–2` on CI only | — |
| Hardcoded prod URL | P0–P1 | Env guard; block destructive tests | — |
| Page objects assert everything | P3 | Prefer expects in specs (team norm) | — |
| Empty `pages/` unused | P2 | Wire fixtures or delete | — |
| Mixed Cypress leftover | P1 | Finish migration | `cypress-to-playwright-ts-pom` |

## Search hints (for agents)

Look for: `waitForTimeout`, `page.$`, `xpath=`, `nth(`, `password`, `apiKey`, `storageState`, `beforeEach`, `request.(get|post)`, `page.route`, `test.describe.only`, hardcoded `https://`.
