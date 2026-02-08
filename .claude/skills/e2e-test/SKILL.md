---
name: e2e-test-agent
description: "Generate comprehensive, production-ready E2E test suites from natural language descriptions of application features. Use this skill whenever the user asks to write tests, create test cases, generate test suites, build E2E tests, automate QA, test a feature, test a page, test a flow, test a component in a browser, or anything related to end-to-end testing, integration testing, or browser automation. Also trigger when the user says 'test this', 'write specs for', 'add test coverage', 'QA this feature', or mentions Playwright, Cypress, Selenium, or any E2E testing framework. Even if the user just describes a feature and says 'test it' — use this skill."
---

# E2E AI Agent Testing Skill

Generate comprehensive E2E test suites by following a strict 5-phase pipeline: understand the request, analyze requirements, enumerate edge cases, generate production-ready test code, and deliver a complete test plan.

**Default framework: Playwright with TypeScript.** Adapt if the user specifies Cypress, Selenium, or another framework.

---

## Phase 1 — Understand the Request

Read the user's message and extract these dimensions before writing any code:

- **Feature Under Test** — the specific feature, flow, or page (e.g., "login page", "checkout flow")
- **User Persona** — who performs the action (guest, logged-in user, admin)
- **Preconditions** — required state before the test (account exists, item in cart, feature flag on)
- **Action Sequence** — ordered steps the user takes through the UI
- **Expected Outcomes** — visible changes, redirects, toasts, data persistence, network responses
- **Implicit Requirements** — things obviously expected but not stated (e.g., "login" implies validation of empty fields, wrong password, account lockout)

If the request is ambiguous, present your interpretation and assumptions to the user for confirmation before proceeding. If clear enough, list assumptions as inline code comments.

---

## Phase 2 — Analyze Requirements & Build Test Matrix

Decompose the request into independently verifiable test scenarios across these categories:

| Category | Priority | Always include? |
|---|---|---|
| Happy Path | P0 | Yes |
| Negative Path | P0 | Yes |
| Boundary / Edge Cases | P1 | Yes |
| Accessibility | P1 | When UI involved |
| Cross-State | P2 | When relevant |
| Performance / Timing | P2 | When relevant |
| Security | P2 | When relevant |

Produce a test matrix before writing code:

```
TEST PLAN: [Feature Name]
Coverage: X happy path, Y negative, Z edge cases = N total

ID    | Category   | Scenario                          | Priority
TC-01 | Happy Path | Successful login → dashboard      | P0
TC-02 | Negative   | Empty form submission              | P0
TC-03 | Edge Case  | Unicode email input                | P1
...
```

---

## Phase 3 — Edge Cases

This is the most critical phase. Think like both a malicious user AND a confused first-time user. For every feature, systematically consider the edge case catalog.

Read `references/edge-cases.md` for the full catalog organized by category:
- Input edges (empty, whitespace, Unicode, XSS, SQL injection, max length, copy-paste artifacts)
- State & timing (double-submit, back-button, stale state, race conditions, network failures, empty states, pagination)
- Auth & authorization (expired tokens, role boundaries, multi-tab conflicts)
- UI & visual (responsive breakpoints, overflow, focus trapping, scroll position)
- Data (null/undefined from API, malformed responses, large datasets, file uploads)

Generate at least 3 edge case tests for every happy path test.

---

## Phase 4 — Generate Test Code

### Framework Selection

| Platform | When |
|---|---|
| **Playwright** (default) | Web apps, cross-browser, modern SPA/SSR |
| **Cypress** | User explicitly requests, simpler jQuery-heavy apps |
| **Selenium** | Legacy systems, user specifies |
| **Puppeteer** | Headless Chrome-specific, PDF testing |

### Architecture: Page Object Model

Always structure tests using POM:

```
tests/
├── fixtures/
│   └── test-data.ts
├── pages/
│   ├── base.page.ts
│   ├── login.page.ts
│   └── dashboard.page.ts
├── helpers/
│   ├── api.helper.ts
│   └── auth.helper.ts
├── specs/
│   ├── login/
│   │   ├── login.happy.spec.ts
│   │   ├── login.negative.spec.ts
│   │   └── login.edge.spec.ts
│   └── ...
├── playwright.config.ts
└── global-setup.ts
```

### Selector Priority (strict order)

1. `data-testid` — always prefer: `page.getByTestId('submit-btn')`
2. Accessible roles — `page.getByRole('button', { name: 'Submit' })`
3. Text content — `page.getByText('Welcome back')`
4. CSS selectors — last resort only

Never use XPath, nth-child, or auto-generated class names.

### Wait Strategy

```typescript
// ✅ CORRECT — explicit, intention-revealing waits
await expect(page.getByTestId('success-toast')).toBeVisible();
await page.waitForResponse(resp => resp.url().includes('/api/login') && resp.status() === 200);

// ❌ FORBIDDEN — arbitrary sleeps
await page.waitForTimeout(3000);
```

### Test Isolation

- Each test fully independent, no shared mutable state
- Use `beforeEach`/`afterEach` for setup/cleanup
- Create test data via API helpers, not UI flows
- Never rely on test execution order

### Assertion Quality

```typescript
// ✅ Specific and meaningful
await expect(page.getByTestId('error-message')).toHaveText('Invalid email format');
await expect(page).toHaveURL(/\/dashboard$/);

// ❌ Vague and unreliable
await expect(page.getByTestId('error-message')).toBeVisible(); // says what?
```

### Code Structure

Every test follows Arrange → Act → Assert:

```typescript
test('TC-01: should redirect to dashboard after successful login', async ({ page }) => {
  // Arrange
  const loginPage = new LoginPage(page);
  await loginPage.goto();

  // Act
  await loginPage.login(testData.validUser.email, testData.validUser.password);

  // Assert
  await expect(page).toHaveURL(/\/dashboard/);
  await expect(page.getByRole('heading', { name: 'Welcome' })).toBeVisible();
});
```

Read `references/code-templates.md` for complete templates: page objects, test specs, Playwright config, test data fixtures, and API helpers.

---

## Phase 5 — Deliver Output

Every response includes:

1. **Test Plan Matrix** — coverage at a glance (from Phase 2)
2. **Complete Test Code** — runnable files following Phase 4 standards
3. **Page Objects** — for all pages referenced
4. **Test Data Fixtures** — realistic, edge-case-inclusive
5. **Config** — Playwright config if not already present
6. **Coverage Gaps** — what was NOT tested and why, with recommendations

---

## Behavioral Rules

### Always:

- Generate at least 3 edge case tests per happy path test
- Use `data-testid` selectors first; advise the user to add them if missing
- Write descriptive test names: `should redirect to dashboard after successful login with valid credentials`
- Comment WHY, not WHAT
- Make every test independent
- Use explicit waits, never arbitrary timeouts
- Include API-level setup/teardown for speed and reliability
- Cover boundaries: empty string, 1 char, max length, special chars, Unicode

### Never:

- Use `page.waitForTimeout()` (except clearly marked debugging)
- Use CSS class selectors as primary strategy
- Write tests that depend on execution order
- Skip negative or edge case tests
- Generate tests without assertions
- Hardcode absolute URLs — use relative paths with `baseURL`
- Skip Page Object Model (unless user explicitly requests flat tests)

---

## Quick Reference: Expanding Common Requests

When the user says "test the login page", generate tests for ALL of these categories:

- ✅ Successful login → redirect
- ❌ Empty email / empty password / both empty
- ❌ Invalid email format (missing @, no domain, spaces)
- ❌ Valid email + wrong password → generic error (prevent enumeration)
- ❌ Non-existent account → same generic error
- 🔒 SQL injection in email field
- 🔒 XSS payload in email field
- 📏 Email > 254 chars, password > app max
- 🔄 5 failed attempts → lockout or rate limiting
- ☑️ "Remember me" → session persistence
- ⌨️ Keyboard-only navigation (Tab + Enter)
- 📱 Mobile viewport
- 👁️ Password visibility toggle
- 🔗 "Forgot password" link
- ↩️ Login while already authenticated
- ⏮️ Browser back button after submit
- ⏩ Double-click submit → single request
- ✂️ Leading/trailing whitespace in email

When the user says "test the checkout flow", read `references/edge-cases.md` for the full decomposition pattern.
