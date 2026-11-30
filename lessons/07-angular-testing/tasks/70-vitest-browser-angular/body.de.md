Deine Specs wiederholen immer dasselbe Ritual: das `TestBed{:ts}` konfigurieren, die Komponente erzeugen, Inputs setzen, mit `whenStable(){:ts}` warten und bei der `page{:ts}` einen Locator anfragen. `vitest-browser-angular` (bereits installiert) fasst all das in einer Funktion zusammen: `render(){:ts}`.

`render(Component, options){:ts}` erzeugt die Komponente, setzt ihre Inputs, wartet, bis sie stabil ist, und gibt Locators zurück, die an sie gebunden sind. Nützliche Optionen sind `inputs{:ts}`, `providers{:ts}` und `withRouting{:ts}` (Routen und eine Start-Route). Das Ergebnis bietet `locator{:ts}` (Abfragen innerhalb der Komponente) und `screen{:ts}` (Abfragen im gesamten Dokument, etwa für Overlays).

Dies ist eine **Bonusaufgabe**. Bearbeite sie, wenn du noch Zeit hast. Die übrigen Aufgaben hängen nicht davon ab.

---

- **Book-Card-Spec refaktorieren** Ersetze in `book-card.template.spec.ts` den Helper `renderBookCard(){:ts}` durch `render(BookCard, { inputs: { book }, providers: [BookMarkerStore] }){:ts}` (Import aus `vitest-browser-angular`). Verwende den zurückgegebenen `locator{:ts}` als `root{:ts}`. `TestBed{:ts}` und `whenStable(){:ts}` werden nicht mehr benötigt.

---

- **Such-Spec refaktorieren** Rendere die Seite in `books-page-search.spec.ts` mit `render(BooksPage, { providers }){:ts}`. Verwende den zurückgegebenen `screen{:ts}` statt `page{:ts}`, um die Überschrift und das Suchfeld zu finden.

---

- **Navigations-Spec refaktorieren** Entferne in `book-navigation.spec.ts` das `beforeEach(){:ts}` und den `RouterTestingHarness{:ts}`. Rendere die Seite mit den echten Routen:
  - `render(BooksPage, { withRouting: { routes: bookRoutes, initialRoute: '/' }, providers }){:ts}`
  - Lies die URL aus `screen.router.url{:ts}` statt aus `TestBed.inject(Router){:ts}`.

---

- **Vergleichen** Welche Version liest sich für dich leichter? Was verbirgt `render(){:ts}`, und wann ist das einfache `TestBed{:ts}` die bessere Wahl?

Führe `npx nx test feature-books{:bash}` aus.
