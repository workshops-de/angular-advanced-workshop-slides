- **Den Kernpfad schreiben** Die Locators sind dieselben, die du in den Browser-Mode-Tests verwendet hast. Das `expect{:ts}` von Playwright wiederholt wie `expect.element{:ts}`.

```ts
// apps/bookmonkey-client-e2e/src/books.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Books core path', () => {
  test('search for a book and open its detail page', async ({ page }) => {
    await page.goto('/');
    await page.getByRole('link', { name: 'Books', exact: true }).click();
    await expect(page).toHaveURL(/\/books$/);

    await page.getByRole('searchbox').fill('Hobbit');

    const hits = page.getByRole('heading', { level: 3, name: /Hobbit/ });
    await expect(hits.first()).toBeVisible();

    await page.getByRole('link', { name: 'More' }).first().click();

    await expect(page).toHaveURL(/\/books\/detail\/\d+/);
    await expect(page.getByRole('heading', { level: 1, name: /Hobbit/ })).toBeVisible();
  });
});
```

`first(){:ts}` ist nötig, weil die Suche mehrere Bücher zurückgeben kann. Die Seite hat außerdem zwei `h1`-Elemente, daher wird die Überschrift über ihren Namen gefunden.
