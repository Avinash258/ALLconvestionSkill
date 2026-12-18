# Unstructured Playwright smells → fix

| Smell | Fix |
|-------|-----|
| Locators in `test()` | Extract to page/component; re-harvest via `playwright-locator-harvester` |
| Duplicated login | `storageState` or `flows/authenticate` + fixture |
| `page.waitForTimeout(n)` | `expect(locator)` / `waitForURL` / `waitForResponse` |
| `page.$` / ElementHandle | Locators only |
| Soft `isVisible` then branch without expect | Prefer deterministic `expect` |
| Hardcoded full URLs | `baseURL` + relative paths |
| Secrets in specs | env / CI secrets |
| One 2k-line spec file | Split by feature under `tests/ui|api|hybrid` |
| Page class returns selectors as strings | Private `Locator` fields |
| Assertions inside pages (team dislike) | Move expects to specs unless existing convention keeps them |
| `request` ad hoc in every UI test | `api/*Api` clients |
| Mixing mocked `route` and real API unclearly | Document; separate `hybrid` vs mocked describe tags |
| JS specs in TS monorepo | Convert touched files to `.ts` |
| No `BasePage` but shared goto/helpers | Add thin `BasePage` |
| Fixtures file unused | Wire pages into `test.extend` |
| Flaky `nth()` lists | Row by name / test-id; harvester scoping rules |
| Commented-out tests | Track in summary; delete only with approval |

## Severity guide

- **P0:** secrets committed, tests not runnable, broken imports after move
- **P1:** selector soup, sleeps, duplicated auth
- **P2:** folder tidy, naming consistency, JS→TS on untouched files
