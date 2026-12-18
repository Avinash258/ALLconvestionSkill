# Refactor patterns (safe increments)

## A. Extract page from one spec

1. Identify locator clusters for one screen
2. Run `playwright-locator-harvester` (improve while moving)
3. Create `pages/FooPage.ts`
4. Add fixture `fooPage`
5. Replace inline locators in that spec only
6. Run that spec file → green → next file

## B. Introduce storageState auth

1. Add `global-setup.ts` login (UI or API)
2. Save `.auth/user.json`
3. Point project `use.storageState`
4. Delete redundant UI login from tests that only needed a session
5. Keep one explicit login test for the login page itself

## C. Split god file

1. Group `test.describe` blocks by feature
2. Move groups to `tests/ui/<feature>.spec.ts`
3. Shared `beforeEach` → fixture or describe-level hook in each file
4. Delete empty original when done

## D. API client extraction

1. Collect unique endpoints used in specs
2. Create `UsersApi` (etc.) methods
3. Replace `request.post('/users', …)` with `usersApi.create(…)`
4. UI+API specs → `tests/hybrid/`

## E. JS → TS

1. Rename to `.ts` when editing
2. Type page constructors and API bodies (`unknown` or interfaces)
3. Ensure `tsconfig` includes test paths; fix only errors you touch unless user wants full `tsc` clean

## F. Parallel safety

1. Remove shared mutable module state
2. Prefer isolated context (Playwright default)
3. Unique test data (`workerIndex`, random helpers)

## Do / don't

**Do:** keep commits/slices reviewable; re-run affected tests often  
**Don't:** big-bang move all files + rename everything + change locators in one shot without smoke runs
