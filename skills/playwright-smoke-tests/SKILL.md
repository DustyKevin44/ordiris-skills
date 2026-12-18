---
name: playwright-smoke-tests
description: Production-safe implementation guide for Playwright E2E Smoke Test Suite.
category: testing
tags:
- playwright
- e2e
- typescript
version: 1.0.0
---

## When to Use<br>Use this skill to set up a lightweight, maintainable Playwright E2E smoke test suite for your web application.<br><br>## Execution Steps<br>1. **Install Playwright**: `npm install @playwright/test`<br>2. **Initialize Configuration**: Run `npx playwright install` and `npx playwright codegen --target=typescript` to generate initial configuration files.<br>3. **Create Test File**: Create a file named `smoke.test.ts` in the `tests` directory.<br>4. **Write Smoke Tests**: Add basic tests to verify critical paths, e.g.,:<br>```typescript<br>import { test, expect } from '@playwright/test';<br><br>test('Homepage loads successfully', async ({ page }) => {<br>  await page.goto('https://your-app.com');<br>  await expect(page).toHaveTitle(/Your App/);<br>});<br>```<br>5. **Run Tests**: Execute tests with `npx playwright test`.<br><br>## Guardrails<br>- Ensure tests are lightweight and focus on critical user flows.<br>- Avoid complex setup and teardown logic.<br>- Regularly review and update tests to reflect changes in the application.<br><br>## Verify<br>1. **Test Execution**: Run `npx playwright test` to ensure all tests pass.<br>2. **Check Coverage**: Ensure that the smoke tests cover key functionalities without being exhaustive.<br>3. **Continuous Integration**: Integrate the test suite into your CI pipeline using a command like `npx playwright test`.
