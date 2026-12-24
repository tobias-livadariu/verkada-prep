# Playwright end-to-end testing

End-to-end tests use a browser to check what a user can actually do. Cover one or two high-value workflows end to end and keep large test matrices at the domain or API level. Use a synthetic test site with isolated data.

## Write a stable browser test

- Use roles and labels such as `getByRole("button", { name: "Approve" })`. These exercise visible names and usually survive CSS changes.
- Use web-first assertions such as `await expect(locator).toHaveText(...)`, which wait for the expected state. Avoid fixed sleeps.
- Create independent fixtures for each test or worker. Use separate browser contexts when representing staff and visitors in the same test.
- Choose which dependency to stub. A real local API exercises the contract and persistence. A fake external notification or model provider keeps the test deterministic.
- Store traces and reports for failures in CI and inspect the actions, snapshots, and requests during triage. [Playwright best practices](https://playwright.dev/docs/best-practices) · [Trace viewer](https://playwright.dev/docs/trace-viewer)

```ts
import { expect, test } from "@playwright/test";

test("staff can approve a pending contractor visit", async ({ page }) => {
  await page.goto("/review");
  await page.getByRole("link", { name: "Contractor demo visit" }).click();
  await expect(page.getByRole("status")).toHaveText("Pending review");
  await page.getByRole("button", { name: "Approve" }).click();
  await expect(page.getByRole("status")).toHaveText("Approved");
});
```

This snippet assumes a configured `baseURL`, an authenticated staff fixture, and a seeded contractor visit. Add those to the capstone before running `npx playwright test`. Add a second test for a conflict and a third for a kiosk reconnect with an update made while offline. [Playwright installation](https://playwright.dev/docs/intro) · [Go capstone](../../backend/go/capstone.md)
