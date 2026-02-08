# Code Templates

Complete, production-ready templates for Playwright E2E tests. Copy and adapt these for every test suite you generate.

---

## Table of Contents

1. [Playwright Config](#playwright-config)
2. [Base Page Object](#base-page-object)
3. [Feature Page Object](#feature-page-object)
4. [Test Spec Structure](#test-spec-structure)
5. [Test Data Fixtures](#test-data-fixtures)
6. [API Helper](#api-helper)
7. [Auth Helper](#auth-helper)
8. [Global Setup](#global-setup)
9. [Common Patterns](#common-patterns)

---

## Playwright Config

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/specs',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 4 : undefined,
  reporter: [
    ['html', { open: 'never' }],
    ['junit', { outputFile: 'results/junit.xml' }],
    ['list'],
  ],
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 10_000,
    navigationTimeout: 30_000,
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
  ],
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## Base Page Object

```typescript
// tests/pages/base.page.ts
import { type Page, type Locator, expect } from '@playwright/test';

export abstract class BasePage {
  readonly page: Page;

  constructor(page: Page) {
    this.page = page;
  }

  /** Navigate to the page's URL. Subclasses set their own path. */
  abstract goto(): Promise<void>;

  /** Wait for the page to be fully loaded and ready for interaction. */
  async waitForReady(): Promise<void> {
    await this.page.waitForLoadState('networkidle');
  }

  /** Get the current page URL path (without base). */
  get currentPath(): string {
    return new URL(this.page.url()).pathname;
  }

  /** Assert a toast/notification message appears. */
  async expectToast(message: string | RegExp): Promise<void> {
    const toast = this.page.getByRole('alert').or(this.page.getByTestId('toast'));
    await expect(toast).toContainText(message);
  }

  /** Assert the page redirected to a given path. */
  async expectRedirectTo(pathPattern: RegExp): Promise<void> {
    await expect(this.page).toHaveURL(pathPattern);
  }

  /** Check if an element is in viewport (useful for scroll tests). */
  async isInViewport(locator: Locator): Promise<boolean> {
    const box = await locator.boundingBox();
    if (!box) return false;
    const viewport = this.page.viewportSize();
    if (!viewport) return false;
    return box.y >= 0 && box.y + box.height <= viewport.height;
  }
}
```

---

## Feature Page Object

```typescript
// tests/pages/login.page.ts
import { type Page, type Locator } from '@playwright/test';
import { BasePage } from './base.page';

export class LoginPage extends BasePage {
  // Locators — defined once, reused everywhere
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly emailError: Locator;
  readonly passwordError: Locator;
  readonly generalError: Locator;
  readonly forgotPasswordLink: Locator;
  readonly rememberMeCheckbox: Locator;
  readonly passwordToggle: Locator;

  constructor(page: Page) {
    super(page);
    this.emailInput = page.getByTestId('email-input');
    this.passwordInput = page.getByTestId('password-input');
    this.submitButton = page.getByTestId('submit-button');
    this.emailError = page.getByTestId('email-error');
    this.passwordError = page.getByTestId('password-error');
    this.generalError = page.getByTestId('general-error');
    this.forgotPasswordLink = page.getByRole('link', { name: /forgot password/i });
    this.rememberMeCheckbox = page.getByRole('checkbox', { name: /remember me/i });
    this.passwordToggle = page.getByTestId('password-toggle');
  }

  async goto(): Promise<void> {
    await this.page.goto('/login');
    await this.waitForReady();
  }

  async fillEmail(email: string): Promise<void> {
    await this.emailInput.fill(email);
  }

  async fillPassword(password: string): Promise<void> {
    await this.passwordInput.fill(password);
  }

  async clickSubmit(): Promise<void> {
    await this.submitButton.click();
  }

  /** Convenience: fill and submit in one call. */
  async login(email: string, password: string): Promise<void> {
    await this.fillEmail(email);
    await this.fillPassword(password);
    await this.clickSubmit();
  }

  /** Submit the form using keyboard only (accessibility). */
  async loginViaKeyboard(email: string, password: string): Promise<void> {
    await this.emailInput.focus();
    await this.page.keyboard.type(email);
    await this.page.keyboard.press('Tab');
    await this.page.keyboard.type(password);
    await this.page.keyboard.press('Enter');
  }
}
```

---

## Test Spec Structure

```typescript
// tests/specs/login/login.happy.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { testData } from '../../fixtures/test-data';
import { ApiHelper } from '../../helpers/api.helper';

test.describe('Feature: Login — Happy Path', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page, request }) => {
    // Seed test user via API (fast, reliable)
    const api = new ApiHelper(request);
    await api.seedUser(testData.validUser);

    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test.afterEach(async ({ request }) => {
    const api = new ApiHelper(request);
    await api.cleanup();
  });

  test('TC-01: should redirect to dashboard after successful login', async ({ page }) => {
    // Act
    await loginPage.login(testData.validUser.email, testData.validUser.password);

    // Assert
    await expect(page).toHaveURL(/\/dashboard/);
    await expect(page.getByRole('heading', { name: /welcome/i })).toBeVisible();
  });

  test('TC-02: should display user name in header after login', async ({ page }) => {
    await loginPage.login(testData.validUser.email, testData.validUser.password);

    await expect(page.getByTestId('user-display-name')).toHaveText(testData.validUser.name);
  });
});
```

```typescript
// tests/specs/login/login.negative.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';
import { testData } from '../../fixtures/test-data';

test.describe('Feature: Login — Negative Path', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test('TC-10: should show email required error on empty email', async () => {
    await loginPage.fillPassword('anyPassword');
    await loginPage.clickSubmit();

    await expect(loginPage.emailError).toHaveText(/email is required/i);
  });

  test('TC-11: should show password required error on empty password', async () => {
    await loginPage.fillEmail('user@example.com');
    await loginPage.clickSubmit();

    await expect(loginPage.passwordError).toHaveText(/password is required/i);
  });

  test('TC-12: should show both errors when form is completely empty', async () => {
    await loginPage.clickSubmit();

    await expect(loginPage.emailError).toBeVisible();
    await expect(loginPage.passwordError).toBeVisible();
  });

  test('TC-13: should show generic error for wrong password (no enumeration)', async () => {
    await loginPage.login('valid@example.com', 'WrongPassword123!');

    // The error must NOT reveal whether the email exists
    await expect(loginPage.generalError).toHaveText(/invalid email or password/i);
  });
});
```

```typescript
// tests/specs/login/login.edge.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../../pages/login.page';

test.describe('Feature: Login — Edge Cases', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test('TC-20: should reject email with XSS payload', async () => {
    await loginPage.login('<script>alert("xss")</script>', 'password');

    await expect(loginPage.emailError).toBeVisible();
    // Verify no script execution
    const dialogPromise = loginPage.page.waitForEvent('dialog', { timeout: 1000 }).catch(() => null);
    expect(await dialogPromise).toBeNull();
  });

  test('TC-21: should handle Unicode email gracefully', async () => {
    await loginPage.login('用户@例え.jp', 'password123');

    // Should either accept (IDN support) or show validation error — not crash
    const errorOrDashboard = loginPage.generalError.or(loginPage.page.getByTestId('dashboard'));
    await expect(errorOrDashboard).toBeVisible();
  });

  test('TC-22: should trim whitespace from email', async () => {
    await loginPage.login('  user@example.com  ', 'correctPassword');

    // If trimming works, should succeed. If not, should show clear error.
    // Adjust assertion based on app behavior.
  });

  test('TC-23: should prevent double-submit on rapid clicks', async ({ page }) => {
    const apiCalls: string[] = [];
    page.on('request', req => {
      if (req.url().includes('/api/auth/login')) apiCalls.push(req.url());
    });

    await loginPage.fillEmail('user@example.com');
    await loginPage.fillPassword('password123');
    await loginPage.submitButton.dblclick();

    // Allow time for potential duplicate
    await page.waitForTimeout(500);
    expect(apiCalls.length).toBeLessThanOrEqual(1);
  });

  test('TC-24: should be fully navigable via keyboard only', async () => {
    await loginPage.loginViaKeyboard('user@example.com', 'password123');

    // Verify the form was submitted (response appeared)
    const anyResult = loginPage.generalError.or(loginPage.page.locator('[data-testid="dashboard"]'));
    await expect(anyResult).toBeVisible();
  });

  test('TC-25: should handle extremely long email (>254 chars)', async () => {
    const longEmail = 'a'.repeat(250) + '@example.com';
    await loginPage.login(longEmail, 'password');

    await expect(loginPage.emailError).toBeVisible();
  });
});
```

---

## Test Data Fixtures

```typescript
// tests/fixtures/test-data.ts

export const testData = {
  validUser: {
    name: 'Test User',
    email: 'testuser@example.com',
    password: 'SecurePass123!',
  },
  adminUser: {
    name: 'Admin User',
    email: 'admin@example.com',
    password: 'AdminPass456!',
    role: 'admin',
  },
  invalidEmails: [
    '',                                      // empty
    '   ',                                   // whitespace only
    'notanemail',                            // missing @
    'user@',                                 // missing domain
    '@example.com',                          // missing local part
    'user@@example.com',                     // double @
    'user @example.com',                     // space in email
    '<script>alert("xss")</script>',         // XSS payload
    "'; DROP TABLE users; --",              // SQL injection
    'a'.repeat(250) + '@example.com',        // over max length
    'user@' + 'a'.repeat(250) + '.com',      // long domain
  ],
  invalidPasswords: [
    '',                                      // empty
    '   ',                                   // whitespace only
    'short',                                 // too short
    'a'.repeat(200),                         // very long
    'nouppercase123!',                       // missing uppercase
    'NOLOWERCASE123!',                       // missing lowercase
    'NoNumbers!',                            // missing digits
    'NoSpecial123',                          // missing special chars
  ],
  specialCharacterStrings: [
    '<img src=x onerror=alert(1)>',          // XSS via image
    '{{constructor.constructor("return this")()}}',  // Prototype pollution
    '${7*7}',                                // Template injection
    '%00',                                   // Null byte
    '../../../etc/passwd',                   // Path traversal
    'user\u200Bname',                        // Zero-width space
    '👨‍👩‍👧‍👦',                                    // Complex emoji
    'café résumé',                           // Diacritics
    'العربية',                               // RTL text
    '中文テスト',                              // CJK characters
  ],
} as const;
```

---

## API Helper

```typescript
// tests/helpers/api.helper.ts
import { type APIRequestContext } from '@playwright/test';

export class ApiHelper {
  constructor(private request: APIRequestContext) {}

  /** Create a test user via API (bypasses UI for speed). */
  async seedUser(user: { email: string; password: string; name: string; role?: string }) {
    const response = await this.request.post('/api/test/seed-user', { data: user });
    if (!response.ok()) {
      throw new Error(`Failed to seed user: ${response.status()} ${await response.text()}`);
    }
    return response.json();
  }

  /** Delete all test data created during this test run. */
  async cleanup() {
    await this.request.post('/api/test/cleanup');
  }

  /** Get an auth token for API-level setup without going through UI login. */
  async getAuthToken(email: string, password: string): Promise<string> {
    const response = await this.request.post('/api/auth/login', {
      data: { email, password },
    });
    const body = await response.json();
    return body.token;
  }

  /** Seed arbitrary data — pass any endpoint and payload. */
  async seed(endpoint: string, data: Record<string, unknown>) {
    const response = await this.request.post(endpoint, { data });
    if (!response.ok()) {
      throw new Error(`Seed failed: ${endpoint} → ${response.status()}`);
    }
    return response.json();
  }
}
```

---

## Auth Helper

```typescript
// tests/helpers/auth.helper.ts
import { type Page, type BrowserContext } from '@playwright/test';

/**
 * Set authentication state directly via storage state (skip UI login).
 * Requires an authenticated storageState JSON file.
 */
export async function loginAsUser(
  page: Page,
  user: { email: string; password: string },
): Promise<void> {
  // Option A: API login and inject token
  const response = await page.request.post('/api/auth/login', {
    data: { email: user.email, password: user.password },
  });
  const { token } = await response.json();

  // Inject token into page context (adapt based on how app stores auth)
  await page.evaluate((t) => {
    localStorage.setItem('auth_token', t);
  }, token);

  // Reload to pick up the auth state
  await page.reload();
}

/**
 * Create a fresh browser context with pre-authenticated state.
 * Use for tests that need a logged-in user from the start.
 */
export async function createAuthenticatedContext(
  browser: any,
  storageStatePath: string,
): Promise<BrowserContext> {
  return browser.newContext({ storageState: storageStatePath });
}
```

---

## Global Setup

```typescript
// global-setup.ts
import { type FullConfig } from '@playwright/test';

async function globalSetup(config: FullConfig) {
  const baseURL = config.projects[0].use.baseURL;

  // Verify the application is running before starting tests
  try {
    const response = await fetch(`${baseURL}/health`);
    if (!response.ok) {
      throw new Error(`App health check failed: ${response.status}`);
    }
    console.log('✅ Application is healthy');
  } catch (error) {
    console.error('❌ Application is not running at', baseURL);
    throw error;
  }

  // Seed global test data if needed
  // await fetch(`${baseURL}/api/test/global-seed`, { method: 'POST' });
}

export default globalSetup;
```

---

## Common Patterns

### Intercepting Network Requests

```typescript
// Mock an API response
await page.route('**/api/users', route => {
  route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify([{ id: 1, name: 'Mock User' }]),
  });
});

// Simulate server error
await page.route('**/api/submit', route => {
  route.fulfill({ status: 500, body: 'Internal Server Error' });
});

// Simulate slow response
await page.route('**/api/data', route => {
  setTimeout(() => route.fulfill({ status: 200, body: '{}' }), 5000);
});

// Abort request (network failure)
await page.route('**/api/data', route => route.abort());
```

### Testing Responsive Layouts

```typescript
for (const viewport of [
  { width: 375, height: 667, name: 'mobile' },
  { width: 768, height: 1024, name: 'tablet' },
  { width: 1440, height: 900, name: 'desktop' },
]) {
  test(`should display correctly on ${viewport.name}`, async ({ page }) => {
    await page.setViewportSize({ width: viewport.width, height: viewport.height });
    await page.goto('/');
    // Viewport-specific assertions
  });
}
```

### Waiting for Network Idle

```typescript
// Wait for a specific API response
const responsePromise = page.waitForResponse(
  resp => resp.url().includes('/api/save') && resp.status() === 200
);
await page.getByTestId('save-btn').click();
const response = await responsePromise;
const body = await response.json();
expect(body.success).toBe(true);
```

### Visual Regression (optional add-on)

```typescript
// Requires: npx playwright test --update-snapshots (first run)
test('login page visual regression', async ({ page }) => {
  await page.goto('/login');
  await expect(page).toHaveScreenshot('login-page.png', {
    maxDiffPixelRatio: 0.01,
  });
});
```

### Accessibility Testing with axe-core

```typescript
// npm install @axe-core/playwright
import AxeBuilder from '@axe-core/playwright';

test('login page meets accessibility standards', async ({ page }) => {
  await page.goto('/login');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```
