# Locator harvester examples

## Selenium XPath → role

**Source:** `By.xpath("//button[contains(text(),'Sign in')]")`  

**Harvest:** `page.getByRole('button', { name: 'Sign in' })` — confidence high

## Cypress data-cy

**Source:** `cy.get('[data-cy=order-submit]')`  

**Config:** `testIdAttribute: 'data-cy'`  

**Harvest:** `page.getByTestId('order-submit')` — confidence high

## Tosca absolute path

**Source:** XScan `html/body/div[3]/form/button[2]`  

**Evidence:** button visible name "Create order"  

**Harvest:** `page.getByRole('button', { name: 'Create order' })` — confidence high  

If no evidence: keep xpath + `TODO(locator)` — confidence low

## Labeled input

**Source:** `By.id("emailAddr")` + adjacent `<label>Email</label>`  

**Harvest:** `page.getByLabel('Email')` — confidence high (prefer over `#emailAddr` when label is stable)

## Table row action

**Source:** `cy.get('table tr').eq(2).find('.edit')`  

**Harvest:**

```typescript
page.getByRole('row', { name: /Ada Lovelace/ }).getByRole('button', { name: 'Edit' })
```

## Dialog confirm

**Source:** `.modal .btn-danger`  

**Harvest:**

```typescript
page.getByRole('dialog', { name: 'Delete' }).getByRole('button', { name: 'Delete' })
```

## Icon-only button

**Source:** `button.icon-trash`  

**Evidence:** `aria-label="Delete order"`  

**Harvest:** `page.getByRole('button', { name: 'Delete order' })`  

Else: recommend `data-testid="order-delete"`
