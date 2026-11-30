- **Leeres E2E-Projekt anlegen**

```json
// apps/bookmonkey-client-e2e/project.json
{
  "name": "bookmonkey-client-e2e",
  "$schema": "../../node_modules/nx/schemas/project-schema.json",
  "projectType": "application",
  "sourceRoot": "apps/bookmonkey-client-e2e/src",
  "implicitDependencies": ["bookmonkey-client"],
  "targets": {}
}
```

---

- **Playwright hinzufügen** Der Generator schreibt in den Ordner des angegebenen Projekts, daher legt `--directory=src` die Tests in `src` ab.

```bash
npx nx add @nx/playwright
npx nx g @nx/playwright:configuration --project=bookmonkey-client-e2e --directory=src --webServerCommand="npx nx serve bookmonkey-client" --webServerAddress=http://localhost:4200
```

Beim Herunterladen des Browsers kann der Generator mit `ECONNRESET` fehlschlagen. Installiere ihn dann anschließend mit `npx playwright install chromium{:bash}`.

---

- **Nx-Dev-Server für E2E nutzbar machen**

```json
// apps/bookmonkey-client/project.json
"serve": {
  "continuous": true
}
```

Ergänze `"continuous": true{:json}` im bestehenden `serve`-Target und behalte den Rest bei.

---

- **Generierte Konfiguration aufräumen** Lösche die Einträge _firefox_ und _webkit_ aus `projects{:ts}` in der `playwright.config.mts`. Der Beispieltest:

```ts
// apps/bookmonkey-client-e2e/src/example.spec.ts
import { test, expect } from '@playwright/test';

test('has a Books link', async ({ page }) => {
  await page.goto('/');

  await expect(page.getByRole('link', { name: 'Books', exact: true })).toBeVisible();
});
```

`exact: true{:ts}` ist nötig, weil mehr als ein Link das Wort _Books_ enthält und Playwright bei mehrdeutigen Locators fehlschlägt.
