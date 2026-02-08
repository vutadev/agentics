# Edge Case Catalog

A systematic reference for generating edge case tests. For every feature, walk through each category and ask: "Does this apply?" If yes, generate a test.

---

## Table of Contents

1. [Input Edge Cases](#1-input-edge-cases)
2. [State & Timing Edge Cases](#2-state--timing-edge-cases)
3. [Authentication & Authorization](#3-authentication--authorization)
4. [UI & Visual Edge Cases](#4-ui--visual-edge-cases)
5. [Data Edge Cases](#5-data-edge-cases)
6. [Feature-Specific Patterns](#6-feature-specific-patterns)

---

## 1. Input Edge Cases

### Text Fields

| Edge Case | Test Input | Why It Matters |
|---|---|---|
| Empty string | `""` | Most common validation failure |
| Whitespace-only | `"   "`, `"\t"`, `"\n"` | Often passes `truthy` checks but is semantically empty |
| Single character | `"a"` | Minimum boundary |
| Exactly at max length | `"a".repeat(maxLen)` | Boundary: should succeed |
| One over max length | `"a".repeat(maxLen + 1)` | Boundary: should fail or truncate |
| Leading/trailing whitespace | `" user@test.com "` | Should trim or reject |
| Special HTML characters | `<script>alert('xss')</script>` | XSS prevention |
| SQL injection | `'; DROP TABLE users; --` | SQL injection prevention |
| Path traversal | `../../etc/passwd` | File path injection |
| Unicode emoji | `👨‍👩‍👧‍👦🎉` | Multi-byte character handling |
| RTL text | `العربية` | Right-to-left language support |
| CJK characters | `中文テスト한국어` | East Asian character support |
| Diacritics | `café résumé naïve` | Accented character handling |
| Zero-width characters | `user\u200Bname` | Invisible characters |
| Null byte | `user\x00name` | Null byte injection |
| Very long input | `"a".repeat(100000)` | Memory/performance handling |
| Rich text pasted | Text with hidden formatting | Copy-paste from Word/web |

### Numeric Fields

| Edge Case | Test Input | Why |
|---|---|---|
| Zero | `0` | Often treated as falsy |
| Negative | `-1` | Sign handling |
| MAX_SAFE_INTEGER | `9007199254740991` | JavaScript integer limit |
| Floating point | `0.1 + 0.2` (= 0.30000000000000004) | Precision errors |
| Scientific notation | `1e10` | May bypass validation |
| NaN | `NaN` | Type coercion bugs |
| Infinity | `Infinity` | Extreme value handling |
| Leading zeros | `007` | Octal interpretation |
| Comma-formatted | `1,000` | Locale-specific formatting |

### Email Fields

| Edge Case | Test Input | Why |
|---|---|---|
| Missing @ | `userexample.com` | Basic format validation |
| Missing domain | `user@` | Incomplete address |
| Missing TLD | `user@example` | May be valid in some systems |
| Double @ | `user@@example.com` | Malformed |
| Spaces in email | `user @example.com` | Common typo |
| Plus addressing | `user+tag@example.com` | Valid but sometimes rejected |
| Very long local part | `"a".repeat(65) + "@example.com"` | RFC limit is 64 chars |
| Unicode domain | `user@例え.jp` | Internationalized domain names |
| Case sensitivity | `User@Example.COM` | Should be case-insensitive |

### File Upload Fields

| Edge Case | Test Input | Why |
|---|---|---|
| 0-byte file | Empty file | Edge of file size validation |
| Max size file | File at exact limit | Boundary test |
| Over max size | File 1 byte over limit | Should reject |
| Wrong extension | `.exe` renamed to `.jpg` | MIME type vs extension |
| No extension | `filename` (no dot) | Extension-based validation |
| Special chars in name | `file (1) — copy.pdf` | Filename sanitization |
| Unicode filename | `文件.pdf` | Non-ASCII filenames |
| Corrupted file | Invalid binary data with valid extension | File integrity |
| Double extension | `file.jpg.exe` | Security: extension confusion |
| Very long filename | `"a".repeat(256) + ".pdf"` | OS path limits |

---

## 2. State & Timing Edge Cases

### Double Submission

```typescript
// Test: rapid double-click on submit
test('should only submit form once on double-click', async ({ page }) => {
  const requests: any[] = [];
  page.on('request', req => {
    if (req.url().includes('/api/submit')) requests.push(req);
  });

  await page.getByTestId('submit-btn').dblclick();
  await page.waitForTimeout(500); // Only acceptable for assertion timing

  expect(requests.length).toBe(1);
});
```

### Browser Navigation

- **Back button after form submission** — does it re-submit? Show stale data? Redirect?
- **Forward after going back** — state preserved or reset?
- **Refresh during loading** — duplicate request? Error state?
- **Close tab during async operation** — cleanup happens?

### Session & State

- **Expired token mid-flow** — user fills form, token expires, submits → graceful redirect to login
- **Another tab modifies data** — Tab A views item, Tab B deletes it, Tab A tries to edit
- **Logout in another tab** — Tab A is active, Tab B logs out → Tab A should reflect
- **Local storage cleared** — app relies on localStorage, user clears it mid-session

### Network Conditions

```typescript
// Test: offline during submission
test('should show error when network fails during submit', async ({ page, context }) => {
  await page.goto('/form');
  await page.getByTestId('name-input').fill('Test');

  // Simulate network failure
  await context.setOffline(true);
  await page.getByTestId('submit-btn').click();

  await expect(page.getByTestId('network-error')).toBeVisible();
  await context.setOffline(false);
});
```

- **Slow response** — loading indicator shown? User can't re-submit?
- **Timeout** — what happens after 30s? Retry UI?
- **Intermittent connectivity** — request sent, ack lost, retried

### Empty States

- First-time user with zero data
- List/table with no items
- Search returning no results
- Dashboard with no metrics yet
- Empty notification center

### Pagination Boundaries

- Exactly N items (fills one page perfectly)
- N+1 items (triggers second page with single item)
- 0 items (empty state)
- 1 item
- Deleting last item on a page (should go to previous page)

---

## 3. Authentication & Authorization

### Token & Session

- Token expires during active form editing → submit should redirect to login, not lose data
- Refresh token rotation race condition (two tabs refresh simultaneously)
- Token present but revoked server-side
- Clock skew between client and server affecting JWT validation

### Role Boundaries

```typescript
// Test: non-admin accessing admin route
test('should redirect non-admin from admin route', async ({ page }) => {
  // Login as regular user
  await loginAsUser(page, testData.regularUser);

  // Attempt to navigate to admin page
  await page.goto('/admin/settings');

  // Should be redirected or see forbidden
  await expect(page).toHaveURL(/\/(dashboard|forbidden)/);
});
```

- Admin-only routes accessed by regular user → 403 or redirect
- API endpoints accessed without proper role → proper error
- UI elements visible but disabled for wrong role
- Escalation attempt (modifying role in request payload)

### Multi-Tab / Multi-Session

- Login in Tab A, open Tab B → Tab B should be authenticated
- Logout in Tab A → Tab B should eventually reflect
- Login as User A in Tab A, login as User B in Tab B → no data crossover
- Password changed in one session → other sessions invalidated

---

## 4. UI & Visual Edge Cases

### Responsive Breakpoints

Test at standard viewports:

```typescript
const viewports = [
  { name: 'mobile', width: 375, height: 667 },    // iPhone SE
  { name: 'tablet', width: 768, height: 1024 },    // iPad
  { name: 'desktop', width: 1440, height: 900 },   // Standard desktop
  { name: 'wide', width: 1920, height: 1080 },     // Full HD
];
```

### Content Overflow

- Extremely long username (200 chars) — truncated or wrapped?
- Very long URL in a link — breaks layout?
- Description with no spaces (single 500-char word) — overflow handling?
- Table cell with massive content

### Focus Management

- Modal opens → focus trapped inside
- Modal closes → focus returns to trigger element
- Dropdown opens → arrow keys navigate
- Tab order follows visual order
- Skip-to-content link present and functional

### Scroll Position

- Navigate to page 2 of list, click item, go back → scroll position preserved?
- Anchor links scroll to correct section
- Infinite scroll loads correctly
- Scroll position reset on new route

---

## 5. Data Edge Cases

### API Response Anomalies

```typescript
// Test: handle API returning null for expected fields
test('should handle null username gracefully', async ({ page }) => {
  await page.route('**/api/user/profile', route => {
    route.fulfill({
      status: 200,
      body: JSON.stringify({ name: null, email: 'test@test.com' }),
    });
  });

  await page.goto('/profile');
  // Should not crash, should show fallback
  await expect(page.getByTestId('user-name')).not.toHaveText('null');
});
```

- API returns `null` for a field UI expects as string
- API returns extra unexpected fields (forward compatibility)
- API returns `[]` instead of `null` for empty collection
- API returns wrong types (string "42" instead of number 42)
- API returns HTML error page instead of JSON (502 from proxy)

### Large Datasets

- Table with 10,000 rows — renders? Paginates? Virtual scrolls?
- Autocomplete with 1,000 results — performance? Truncation?
- File list with 500 items — loading indicator?

---

## 6. Feature-Specific Patterns

### Checkout Flow Decomposition

When testing a checkout flow, decompose into these sub-areas:

**Cart manipulation during checkout:** add/remove items, change quantity to 0, apply promo code then remove it

**Address validation:** invalid zip, international address, PO box restrictions, very long address lines, special characters in address

**Payment:** declined card, expired card, insufficient funds, 3D Secure challenge, network timeout during payment processing

**Promo codes:** valid code, expired code, invalid code, case sensitivity, already-used single-use code, minimum order amount not met, stacking rules

**Order totals:** tax recalculation on address change, shipping cost updates on method change, decimal precision, currency formatting

**Race conditions:** stock changes during checkout (item becomes unavailable), price changes during checkout, concurrent checkout of last-in-stock item

**Navigation:** back button at each step (cart → shipping → payment → confirm), refresh at payment step, close tab during processing

### Search Feature Decomposition

**Input:** empty search, single character, special regex characters (`.*+?`), very long query, search injection (`"` and `\`)

**Results:** zero results (empty state), single result, many results (pagination), result ordering consistency

**Filters:** combine multiple filters, clear all filters, filter resulting in zero matches, URL state preservation of filters

**Performance:** debounced input (type fast, only one request after pause), search-as-you-type responsiveness, cancel previous search on new input

### Form Feature Decomposition

**Validation timing:** on blur, on submit, real-time (on change), clearing errors when user starts fixing

**Multi-step forms:** navigation between steps, data persistence across steps, validation per step vs. all at once, browser back through steps

**Auto-save:** dirty state detection, save indicator, conflict resolution, recovery after crash/close
