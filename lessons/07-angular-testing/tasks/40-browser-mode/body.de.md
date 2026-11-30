Deine Tests laufen in einem **echten Browser** (Vitest Browser Mode mit Playwright und Chromium) und nicht in einem simulierten DOM wie jsdom. Deshalb verhalten sich Layout, CSS und echte Browser-APIs wie in Produktion. Das nutzen wir jetzt.

---

- **Das Setup finden** Öffne `libs/feature-books/vite.config.mts` und `src/test-setup.ts`. Finde heraus, wo `test.browser{:ts}` aktiviert und wo der Browser-Provider konfiguriert wird.

---

- **DOM-Abfragen ersetzen** Schreibe `book-card.template.spec.ts` so um, dass `querySelector{:ts}` nicht mehr vorkommt:
  - Schreibe einen Helper `renderBookCard(){:ts}`, der die Komponente erzeugt, mit `whenStable(){:ts}` wartet und `page.elementLocator(fixture.nativeElement){:ts}` zurückgibt (importiere `page{:ts}` aus `vitest/browser`).
  - Finde Titel und Autor über ihre **Rolle**: `root.getByRole('heading', { level: 3 }){:ts}`.
  - Prüfe mit `await expect.element(...).toHaveTextContent(...){:ts}`. Das wiederholt sich automatisch, daher braucht es `expect.poll{:ts}` nicht mehr.

---

- **Testen, was nur ein Browser kann** Ergänze `it('should be visible with a real layout', ...){:ts}` und prüfe `toBeVisible(){:ts}` auf dem Root-Locator. In jsdom sagt diese Prüfung nichts über Layout oder CSS aus.

Führe `npx nx test feature-books{:bash}` aus.
