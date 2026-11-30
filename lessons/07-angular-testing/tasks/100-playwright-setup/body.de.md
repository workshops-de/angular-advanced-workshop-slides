Die Unit- und Integrationstests laufen gegen Fakes. Ein **End-to-End-Test** (E2E) steuert die gesamte App in einem echten Browser gegen das echte Backend. Du verwendest [Playwright](https://playwright.dev) und lässt Nx es einrichten.

---

- **Leeres E2E-Projekt anlegen** Lege `apps/bookmonkey-client-e2e/project.json` von Hand an: ein Projekt vom Typ `application` mit `sourceRoot{:json}` `apps/bookmonkey-client-e2e/src`, ohne Targets und mit `implicitDependencies{:json}` auf `bookmonkey-client`. Es liegt neben der App, sodass Vitest der App die Playwright-Specs nicht aufgreift.

---

- **Playwright hinzufügen** Installiere `@nx/playwright` mit `nx add{:bash}` und führe den Generator `@nx/playwright:configuration` für das neue Projekt aus. Übergib den Dev-Server (`npx nx serve bookmonkey-client`, `http://localhost:4200`) als Web-Server. Prüfe die Flags vorher mit `--help`.

---

- **Nx-Dev-Server für E2E nutzbar machen** Das `e2e`-Target wartet, bis der Server bereit ist. Markiere das `serve`-Target von `bookmonkey-client` als `continuous{:json}`.

---

- **Generierte Konfiguration aufräumen** Behalte in der `playwright.config.mts` nur das Projekt **chromium**. Ersetze im generierten Beispieltest die Erwartung so, dass sie für diese App erfüllt ist: Finde den Link _Books_ in der Sidebar.

---

- **Ausführen** Starte das echte Backend in einem zweiten Terminal mit `npx bookmonkey-api{:bash}`. Führe `npx nx e2e bookmonkey-client-e2e{:bash}` aus. Der Beispieltest muss grün sein.
