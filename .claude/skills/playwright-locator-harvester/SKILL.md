---
name: playwright-locator-harvester
description: >-
  Harvest resilient Playwright TypeScript locators using official best
  practices—role, label, test id, text, then CSS/XPath last. Use whenever
  converting Selenium, Cypress, Tosca, or other suites to Playwright TS POM, when
  adding page objects, fixing flaky selectors, or when another conversion skill
  needs stable locators. Prefer this skill for all locator decisions during
  migration. All conversion targets are TypeScript.
compatibility: Works with Claude Code, GitHub Copilot coding agent, and Agent Skills-compatible tools. Optional: live app URL or DOM/HTML/accessibility snapshot improves harvest quality.
---

# Playwright Locator Harvester

Produce **stable, best-practice Playwright locators** for page objects during conversion or new automation. All Selenium / Cypress / Tosca → Playwright skills **must** use this skill for locator choices instead of blindly copying source selectors.

## When to use

- Any conversion skill is mapping UI controls to Playwright TS (`selenium-csharp-to-playwright-ts-pom`, `java-selenium-to-playwright-ts-pom`, `tosca-to-playwright-ts-pom`, `cypress-to-playwright-ts-pom`, `playwright-unstructured-to-pom-ts`)
- Building or refactoring POM page/component classes
- Replacing brittle XPath/CSS from legacy tools
- User asks to harvest, generate, or improve Playwright locators

## Priority order (mandatory)

Pick the **first** strategy that uniquely and stably identifies the control:

1. **`getByRole`** — buttons, links, headings, textboxes, checkboxes, etc. (accessible name)
2. **`getByLabel`** — form fields with associated labels
3. **`getByPlaceholder`** — only if placeholder is stable and no label
4. **`getByTestId`** — `data-testid` / configured test id (`data-cy`, `data-test`, …)
5. **`getByText`** — unique visible text (avoid long or dynamic copy)
6. **CSS** — structure-light selectors (`#stableId`, `[name="email"]`)
7. **XPath** — **last resort**; mark `TODO(locator): replace`

Never prefer indexed XPath (`div[3]/span[2]`), absolute paths, or auto-generated CSS modules hashes when a higher strategy works.

Full rules: [references/locator-priority.md](references/locator-priority.md).

## Progress checklist

```
Locator Harvest:
- [ ] 1. Identify controls from source (Module / Page / cy.get / By)
- [ ] 2. Gather evidence (DOM, a11y tree, screenshot, HTML, live URL)
- [ ] 3. Rank candidates per priority order
- [ ] 4. Uniqueness + stability check
- [ ] 5. Emit POM locator fields + optional codegen snippet
- [ ] 6. Flag weak locators for test-id requests
```

## Workflow

### 1. Inventory controls

From conversion input, list each interactive/asserted element:

| Field | Example |
|-------|---------|
| Logical name | `submitButton`, `usernameInput` |
| Source selector | Tosca steer / `By.id` / `cy.get` |
| Role in flow | Input / Click / Verify |
| Visible text / label | if known |

### 2. Gather evidence (best available)

Use the richest source available (in order):

1. Live page + Playwright/`page.locator` probing or codegen
2. Accessibility snapshot / Testing Library-style roles
3. HTML fragment / DOM dump
4. Screenshot + source selector only
5. Source selector alone → harvest is **provisional**

If evidence is weak, still emit a locator but tag confidence: `high` | `medium` | `low`.

### 3. Harvest per control

For each control:

1. Walk the priority list
2. Prefer **user-facing** names over implementation details
3. Scope to a region when the page has duplicates (`dialog`, `nav`, section heading)
4. Prefer `page.getByRole('button', { name: 'Save' })` over `.btn-primary`
5. Map Cypress `data-cy` → `getByTestId` with `testIdAttribute: 'data-cy'` when keeping that attribute

Engine-specific translation tips: [references/source-selector-translation.md](references/source-selector-translation.md).

### 4. Uniqueness & stability gates

Before accepting a locator:

- **Unique:** resolves to one element in the intended context (or use `.nth` only with a comment why)
- **Stable:** not tied to CSS-in-JS hashes, ordinal position alone, or volatile copy (dates, counts)
- **Readable:** name matches business language used in the page object method
- **Strict-mode safe:** Playwright strict mode should pass for action locators

If only a brittle source selector exists, keep it temporarily:

```typescript
this.submit = page.locator('xpath=//div[3]/button'); // TODO(locator): low confidence — need role/test-id
```

### 5. Emit output

Default emit **TypeScript** POM fields only (all conversion skills target TS).

```typescript
// LoginPage — harvested locators
private readonly username: Locator;
private readonly password: Locator;
private readonly submit: Locator;

constructor(page: Page) {
  this.username = page.getByLabel('Username');
  this.password = page.getByLabel('Password');
  this.submit = page.getByRole('button', { name: 'Sign in' });
}
```

Also produce a short harvest table for the conversion summary:

| Control | Strategy | Locator | Confidence |
|---------|----------|---------|------------|
| username | label | `getByLabel('Username')` | high |
| submit | role | `getByRole('button', { name: 'Sign in' })` | high |

Templates: [references/output-templates.md](references/output-templates.md).

### 6. Request product improvements when needed

If harvest confidence is `low` for critical paths, recommend adding `data-testid` (or stable roles/names) rather than shipping fragile XPath as final.

## Rules for conversion skills (non-negotiable)

When invoked from a conversion skill:

1. **Do not** 1:1 copy Selenium `By.xpath`, Tosca absolute steers, or Cypress deep CSS chains if a higher-priority locator exists
2. **Do** run this harvest step for every UI page/component converted
3. **Do** set `use.testIdAttribute` when the app’s primary test ids are `data-cy` / `data-test` / etc.
4. **Do** scope locators under dialogs/tables via parent locator or `getByRole('dialog')`
5. **Do not** use `text=` as the only strategy for controls that have a role+name
6. Prefer **one locator field per control**; compose methods for multi-step actions

## Anti-patterns (reject)

- Absolute XPath from root
- Long CSS chains: `div > div > div > span.btn`
- Positional-only: `.row >> nth=3 >> button`
- Dynamic class hashes: `.css-1a2b3c`
- Copying `Thread.sleep` / `cy.wait(500)` instead of fixing the locator/expect
- Exposing raw selector strings as public page API

## Additional resources

- Priority & a11y details: [references/locator-priority.md](references/locator-priority.md)
- Legacy selector translation: [references/source-selector-translation.md](references/source-selector-translation.md)
- Output templates: [references/output-templates.md](references/output-templates.md)
- Examples: [examples.md](examples.md)
