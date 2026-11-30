Bisher hast du jeweils eine Komponente getestet. Ein **Integrationstest** lässt mehrere echte Teile zusammenarbeiten: echte Routen, den echten Router, echte Komponenten und den echten Store. Nur die äußere Grenze (HTTP) wird ersetzt.

Du testest die Navigation von der Bücherliste zur Detailseite.

---

- **Spec-Datei anlegen** `libs/feature-books/src/lib/book-navigation.spec.ts` mit einem `describe('Book navigation', ...){:ts}`-Block und einem `Book{:ts}`-Testobjekt.

---

- **Routen einrichten** Konfiguriere das `TestBed{:ts}` in einem `beforeEach(){:ts}`:
  - `provideRouter(bookRoutes, withComponentInputBinding()){:ts}`. `bookRoutes{:ts}` sind die echten Routen des Features (`book.routes.ts`). Die Detailseite braucht das Input-Binding, um die ISBN aus der URL zu erhalten.
  - einen gefakten `BooksClient{:ts}`, der dein Buch aus `list(){:ts}` zurückgibt.

---

- **Die Navigation testen** `it('opens the detail page when clicking "More" on a book card', ...){:ts}`:
  - Starte die App an der Root-Route mit `RouterTestingHarness.create('/'){:ts}` (Import aus `@angular/router/testing`) und warte darauf mit `await{:ts}`.
  - Klicke auf den Link _More_ mit `page.getByRole('link', { name: 'More' }).click(){:ts}`.
  - Prüfe, dass die URL des `Router{:ts}` die Detail-URL deines Buchs ist. Die Navigation endet asynchron, verwende daher `expect.poll{:ts}`.
  - Prüfe, dass die Überschrift der Detailseite den Buchtitel zeigt.

Führe `npx nx test feature-books{:bash}` aus.
