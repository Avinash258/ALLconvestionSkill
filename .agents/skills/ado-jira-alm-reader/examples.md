# Example ALM brief (excerpt)

## Scope

- Systems: Jira + ADO  
- Jira: project `SHOP`, Fix Version `1.4.0`  
- ADO: Test Plan `SHOP-QA-1.4`, Pipeline `shop-web-ci`

## Requirements

| ID | Type | Title | State | AC summary | Release/Sprint |
|----|------|-------|-------|------------|----------------|
| SHOP-210 | Story | Guest checkout | In Review | Pay without account; email receipt | 1.4.0 |
| SHOP-211 | Story | Save card | To Do | Tokenize; show last4 | 1.4.0 |

### SHOP-210 — Guest checkout

- [ ] User can pay with card without creating an account  
- [ ] Confirmation email sent within 5 minutes  

## Test plan

**Plan:** ADO `SHOP-QA-1.4`

| Case ID | Title | Suite | Linked requirements | Automated |
|---------|-------|-------|---------------------|-----------|
| 8801 | Guest pays with Visa | Checkout | SHOP-210 | no |
| 8802 | Receipt email | Checkout | SHOP-210 | no |

## Coverage gaps

| Requirement | Issue |
|-------------|-------|
| SHOP-211 | No linked tests |

## Pipeline

| Field | Value |
|-------|-------|
| Name | shop-web-ci |
| Triggers | PR + main |
| Test jobs | `e2e-playwright` |
| Artifacts | playwright-report |

## Release

| Field | Value |
|-------|-------|
| Name / version | 1.4.0 |
| Sequence | Dev → QA → Prod |
| Approvals | QA lead on Prod |

## Traceability

| Requirement | Tests | Pipeline job | Release env |
|-------------|-------|--------------|-------------|
| SHOP-210 | 8801, 8802 | e2e-playwright | QA |
| SHOP-211 | — | — | — |

## Suggested next skills

- Author Playwright cases for SHOP-211 after AC finalized  
- `/playwright-framework-review` if e2e job already exists  
- `/pre-pr-review` before PR for new tests  
