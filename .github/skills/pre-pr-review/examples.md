# Example pre-PR review excerpt

## Verdict

**Ready to open PR:** No

## Summary

Branch adds Playwright login POM and three specs. Structure looks good, but `test.only` remains in `login.spec.ts` and a password is hardcoded in the spec. Both are blockers before opening the PR.

## Findings

| ID | Severity | Dimension | Finding | Evidence | Suggestion |
|----|----------|-----------|---------|----------|------------|
| F1 | Blocker | Tests | Focused test left on | `src/tests/ui/login.spec.ts` (`test.only`) | Remove `.only` |
| F2 | Blocker | Security | Password in source | `login.spec.ts` | Use `process.env.PASSWORD` |
| F3 | Should-fix | Playwright | `waitForTimeout(2000)` after click | `checkout.spec.ts` | Use `expect(locator).toBeVisible()` |
| F4 | Nice-to-have | PR hygiene | Mixed “wip” commit messages | `git log` | Squash or reword on PR |

## Fix before PR

1. **[Blocker]** Remove `test.only`
2. **[Blocker]** Move password to env
3. **[Should-fix]** Replace checkout sleep with expect

## Suggested PR title & summary

**Title:** Add Playwright login POM and smoke specs  

**Summary:**
- Introduce LoginPage + fixtures
- Add UI smoke tests for valid/invalid login

**Test plan:**
- [ ] `npx playwright test src/tests/ui/login.spec.ts`
- [ ] Confirm CI Playwright job green
