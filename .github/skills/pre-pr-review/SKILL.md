---
name: pre-pr-review
description: >-
  Review local branch changes before a pull request is raised and suggest
  improvements—correctness, tests, structure, security hygiene, Playwright POM
  standards when applicable, and PR readiness. Use when the user asks for a
  pre-PR review, review before creating a PR, pre-merge checklist on unpushed
  work, or to suggest improvements before opening a pull request.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Requires git access to the working tree and base branch.
---

# Pre-PR Review

Review **changes that would go into a PR** (working tree + commits ahead of base) and produce **actionable improvements before the PR is opened**. Prefer suggest-only; implement fixes only if the user asks.

This runs **before** `gh pr create` / “create pull request”. It is not a substitute for post-PR CI or human review.

## When to use

- User says: review before PR, pre-PR review, check my changes before I open a PR
- Branch has commits or uncommitted work ready to publish
- After a conversion/refactor (Playwright skills) and before raising PR
- User wants a readiness checklist + improvement suggestions

## Defaults

| Choice | Default |
|--------|---------|
| Diff scope | `base...HEAD` + unstaged/staged (full intended PR) |
| Base branch | `main` or `master` (detect); else ask |
| Output | Summary + findings + fix-before-PR backlog |
| Code edits | **Suggest only** unless user says implement/fix |
| Playwright changes | Also apply POM/locator expectations (see below) |

## Progress checklist

```
Pre-PR Review:
- [ ] 1. Detect base branch & collect diff
- [ ] 2. Inventory changed files by area
- [ ] 3. Review against checklist dimensions
- [ ] 4. Playwright-specific checks (if test code touched)
- [ ] 5. Severity-rate findings
- [ ] 6. Emit report + “fix before PR” backlog
- [ ] 7. PR description draft (optional)
```

## Workflow

### 1. Collect scope

Run in parallel:

- `git status`
- `git diff` (unstaged) + `git diff --cached` (staged)
- `git log --oneline <base>..HEAD` (if commits exist)
- `git diff <base>...HEAD` (full branch delta)

If unclear which base: prefer remote default (`main`/`master`), else ask.

State clearly what was reviewed (e.g. “3 commits ahead of main + unstaged files”).

### 2. Inventory

Group files: prod code, tests, config/CI, docs, generated. Note languages and whether Playwright / migration skills output is involved.

### 3. Review dimensions

Use [references/pre-pr-checklist.md](references/pre-pr-checklist.md). Focus on **changed code**, not a full-repo audit (use `playwright-framework-review` for whole-framework maturity).

| Dimension | Look for |
|-----------|----------|
| **Correctness** | Logic bugs, broken imports, incomplete renames, TODOs that block merge |
| **Tests** | Missing tests for behavior changes; skipped/exclusive tests left on |
| **Design** | Unrelated refactors, giant diffs, leaky abstractions |
| **Consistency** | Matches project patterns; new files in right folders |
| **Security / secrets** | Credentials, tokens, `.env`, auth storage committed |
| **CI readiness** | Config broken, scripts missing, lockfile inconsistent |
| **PR hygiene** | Commit noise, debug logs, `.only`, conflict markers |
| **Docs** | User-facing change without README/changelog if repo expects it |

### 4. Playwright / test automation extras

If the diff touches Playwright (or conversion output), also check:

- Specs stay thin; locators in pages (POM)
- Locators follow `playwright-locator-harvester` priority (flag new brittle xpath/nth)
- No new `waitForTimeout` / sleeps
- Fixtures used consistently; no secrets in specs
- `test.only` / `describe.only` absent
- API clients vs raw `request` soup for new API usage

For a full framework score, suggest running `playwright-framework-review` separately.

### 5. Severity

| Level | Meaning | Gate |
|-------|---------|------|
| **Blocker** | Must fix before opening PR | Do not raise PR |
| **Should-fix** | Strongly fix first; acceptable only with explicit waiver | Prefer fix |
| **Nice-to-have** | Can be follow-up issue | OK to PR |

### 6. Required output

```markdown
# Pre-PR review

## Scope
- Base: `<branch>`
- Commits: …
- Dirty tree: yes/no
- Areas: …

## Verdict
**Ready to open PR:** Yes | Yes with waivers | No

## Summary
[2–4 sentences]

## Findings
| ID | Severity | Dimension | Finding | Evidence | Suggestion |
|----|----------|-----------|---------|----------|------------|
| F1 | Blocker | … | … | `path` | … |

## Fix before PR
1. **[Blocker]** …
2. **[Should-fix]** …

## Can defer (post-PR / follow-up)
- …

## Suggested PR title & summary
**Title:** …
**Summary:**
- …
**Test plan:**
- [ ] …

## Related skills
- `playwright-framework-review` — if whole-suite health needed
- `playwright-unstructured-to-pom-ts` / `playwright-locator-harvester` — if structure/locators weak
```

See [references/report-template.md](references/report-template.md) and [examples.md](examples.md).

### 7. Optional next step

If verdict is **Yes** and user asks to create the PR, follow the user’s PR-creation rules (`gh pr create`). If **No**, do not create the PR until blockers are addressed (unless user overrides).

## Rules (non-negotiable)

1. Review the **actual diff**, not imaginary files
2. Every finding needs **evidence** (path / pattern)
3. Separate **Blocker** vs deferrable clearly
4. **Do not** open the PR as part of this skill unless the user explicitly asks after the review
5. **Do not** expand into unrelated refactors in suggestions beyond the diff
6. Secrets in the diff = always **Blocker**

## Additional resources

- Checklist: [references/pre-pr-checklist.md](references/pre-pr-checklist.md)
- Report template: [references/report-template.md](references/report-template.md)
- Examples: [examples.md](examples.md)
