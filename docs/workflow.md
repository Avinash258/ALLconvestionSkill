# Playwright conversion skills workflow

**Target for all conversions: Playwright TypeScript POM**

Image with credit **P Avinash Sharma**:

- `docs/playwright-conversion-skills-linkedin-avinash.jpg`

## Mermaid

```mermaid
flowchart TB
  subgraph Sources["Legacy / source suites"]
    CS["C# Selenium"]
    JV["Java Selenium"]
    TC["Tricentis Tosca"]
    CY["Cypress"]
    UN["Unstructured Playwright"]
  end

  subgraph Shared["Shared quality"]
    LH["playwright-locator-harvester<br/>role → label → test-id"]
  end

  subgraph Target["Target — TypeScript only"]
    POM["Playwright TypeScript POM<br/>@playwright/test<br/>pages · fixtures · api · thin specs"]
  end

  subgraph ALM["Context"]
    ALMREAD["ado-jira-alm-reader"]
  end

  subgraph Ship["Ship"]
    FR["playwright-framework-review"]
    PR["pre-pr-review"]
    OPEN["Open Pull Request"]
  end

  ALMREAD -.-> Sources
  CS --> LH
  JV --> LH
  TC --> LH
  CY --> LH
  UN --> LH
  LH --> POM
  POM --> FR
  FR --> PR
  PR --> OPEN
```

## Skills (all → TypeScript POM)

| Skill | Job |
| --- | --- |
| `selenium-csharp-to-playwright-ts-pom` | C# Selenium → **TS** Playwright POM |
| `java-selenium-to-playwright-ts-pom` | Java Selenium → **TS** Playwright POM |
| `tosca-to-playwright-ts-pom` | Tosca → **TS** Playwright POM |
| `cypress-to-playwright-ts-pom` | Cypress → **TS** Playwright POM |
| `playwright-unstructured-to-pom-ts` | Messy Playwright → **TS** POM |
| `playwright-locator-harvester` | Best-practice **TS** locators |
| `playwright-framework-review` | Gap & maturity audit |
| `pre-pr-review` | Review before raising PR |
| `ado-jira-alm-reader` | Requirements, test plans, pipelines, releases |

## 