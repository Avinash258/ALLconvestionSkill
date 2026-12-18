# Pre-PR checklist

## Correctness

- [ ] Diff compiles / types for touched packages (if quick to verify)
- [ ] No broken imports or renamed leftovers
- [ ] No conflict markers (`<<<<<<<`)
- [ ] Feature flags / env assumptions documented if required
- [ ] Error paths not silently dropped

## Tests

- [ ] Behavior changes have updated or new tests when the repo expects them
- [ ] No `test.only` / `describe.only` / `it.only` / `fdescribe`
- [ ] No accidental `test.skip` of critical paths without reason
- [ ] Snapshots updated intentionally (if any)

## Design & diff quality

- [ ] PR does one job (or clearly listed multiple)
- [ ] No drive-by formatting across unrelated files
- [ ] Dead code / commented-out blocks removed or justified
- [ ] Debug `console.log` / `page.pause()` removed

## Consistency

- [ ] New files follow existing folder conventions
- [ ] Naming matches project style
- [ ] Shared utilities reused instead of duplicated

## Security & secrets

- [ ] No passwords, tokens, API keys, private URLs with embedded creds
- [ ] No committing `.env`, `storageState` with sessions, key files
- [ ] Dangerous prod targeting guarded

## CI & tooling

- [ ] Lockfile updated if dependencies changed
- [ ] Workflow YAML valid if CI changed
- [ ] New scripts referenced correctly in package.json / docs

## Playwright-specific (when applicable)

- [ ] Locators in page objects, not specs
- [ ] Prefer role/label/test-id over new xpath/nth
- [ ] No new `waitForTimeout`
- [ ] Auth via storageState/fixtures when appropriate
- [ ] API usage via clients for non-trivial calls
- [ ] `data-testid` / `testIdAttribute` consistent

## PR hygiene

- [ ] Commits tell a coherent story (or will squash)
- [ ] Ready-made title/summary/test plan available
- [ ] Linked issue / context if team requires it
