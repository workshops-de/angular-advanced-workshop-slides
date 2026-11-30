Bisher hast du eine einzelne Komponente getestet. Jetzt testest du eine ganze Seite so, wie ein Benutzer sie verwendet: Du tippst in das Suchfeld und siehst dir an, was auf dem Bildschirm bleibt. `BooksPage{:ts}` (`libs/feature-books/src/lib/books-page/books-page.ts`) filtert die Bücherliste nach dem Suchbegriff.

In dieser Aufgabe lernst du die Browser-API von Vitest kennen. Sie läuft in einem echten Browser und ist eng an Playwright angelehnt: Du wählst Elemente mit Locators wie `page.getByRole(){:ts}` oder `page.getByTestId(){:ts}` aus und prüfst mit `expect.element(){:ts}`, das so lange wiederholt, bis die Prüfung erfolgreich ist. Die Seite renderst du wie in den früheren Aufgaben mit dem einfachen `TestBed{:ts}`. Der `App`-Test in `apps/bookmonkey-client/src/app/app.spec.ts` ist eine kleine Referenz für den Locator-Stil.

---

- **Spec-Datei anlegen** `libs/feature-books/src/lib/books-page/books-page-search.spec.ts` mit einem `describe('BooksPage search', ...){:ts}`-Block und zwei `Book{:ts}`-Testobjekten (zum Beispiel _Moby Dick_ und _How to win friends_).

---

- **Seite rendern** Schreibe einen Helper `renderBooksPage(){:ts}`, der das `TestBed{:ts}` konfiguriert, `BooksPage{:ts}` erzeugt und mit `whenStable(){:ts}` wartet. Stelle bereit:
  - einen gefakten `BooksClient{:ts}`, dessen `list(){:ts}` beide Bücher als `of([...]){:ts}` zurückgibt. Ersetzt wird nur die HTTP-Grenze, der Store ist echt.
  - `provideRouter([]){:ts}`, weil die Buchkarten Router-Links enthalten.

---

- **Den Ausgangszustand testen** `it('shows all books initially', ...){:ts}`: Beide Titel müssen sichtbar sein. Finde sie über ihre Rolle: `page.getByRole('heading', { level: 3, name: ... }){:ts}`.

---

- **Die Suche testen** `it('keeps only the books matching the search term', ...){:ts}`:
  - Gib _Moby_ in das Suchfeld ein. Es ist eine `searchbox{:ts}`. Verwende `locator.fill(...){:ts}`.
  - Die Überschrift _Moby Dick_ bleibt sichtbar.
  - Zähle die verbleibenden Überschriften. Ein Locator kann mehrere Elemente treffen: `locator.elements(){:ts}` gibt sie zurück. Da der Filter asynchron arbeitet, kapsle die Anzahl in `expect.poll(){:ts}` und erwarte genau eine.

Führe `npx nx test feature-books{:bash}` aus.
