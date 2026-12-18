# Test Automation & ALM Skills

Agent Skills for Playwright migration/refactor/review and reading ADO/Jira ALM context. Compatible with:

- **Claude Code / Claude agent** — `.claude/skills/`
- **GitHub Copilot coding agent** — `.github/skills/`
- **Other Agent Skills clients** — `.agents/skills/`

**All conversion / refactor targets are Playwright TypeScript POM** (`@playwright/test`).

## Skills

### Playwright (target: TypeScript POM)

| Skill | Source → Target |
|-------|-----------------|
| `selenium-csharp-to-playwright-ts-pom` | C# Selenium → **Playwright TypeScript** POM |
| `java-selenium-to-playwright-ts-pom` | Java Selenium → **Playwright TypeScript** POM |
| `tosca-to-playwright-ts-pom` | Tosca → **Playwright TypeScript** POM |
| `cypress-to-playwright-ts-pom` | Cypress → **Playwright TypeScript** POM |
| `playwright-unstructured-to-pom-ts` | Messy Playwright → best-practice **TS** POM |
| `playwright-locator-harvester` | Best-practice **TypeScript** locators |
| `playwright-framework-review` | Audit **TS** Playwright framework |
| `pre-pr-review` | Review branch diff before PR |

### ALM (ADO / Jira)

| Skill | Purpose |
|-------|---------|
| `ado-jira-alm-reader` | Requirements, test plans, pipelines, releases → ALM brief |

Mirrored under `.agents/skills/`, `.claude/skills/`, and `.github/skills/`.

## Suggested flow

```text
ado-jira-alm-reader
  → migrate/refactor (*-to-playwright-ts-pom)
  → playwright-locator-harvester
  → playwright-framework-review (optional)
  → pre-pr-review → open PR
```

Canonical source: `.agents/skills/<skill-name>/`. Keep Claude and GitHub copies in sync when editing.
