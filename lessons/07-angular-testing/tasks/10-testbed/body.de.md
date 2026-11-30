Angular wird mit **Vitest** als Test-Runner ausgeliefert. Jeder Baustein lässt sich isoliert testen. Wir testen die Komponente `BookCard{:ts}` (`libs/feature-books/src/lib/book-card/book-card.ts`) auf die „klassische" Art, direkt über `TestBed{:ts}`.

Schreibe deinen Test in eine neue Datei. Die nächsten Aufgaben verbessern diesen Test Schritt für Schritt, halte ihn daher vorerst schlicht.

---

- **Spec-Datei anlegen** `libs/feature-books/src/lib/book-card/book-card.template.spec.ts` mit einem `describe('BookCard template', ...){:ts}`-Block und einem kleinen `Book{:ts}`-Testobjekt.

---

- **Komponente erzeugen** in einem `beforeEach(){:ts}`:
  - Konfiguriere das `TestBed{:ts}`. `BookCard{:ts}` benötigt den `BookMarkerStore{:ts}`, führe ihn also als Provider auf.
  - Erzeuge die Fixture mit `TestBed.createComponent(BookCard){:ts}`.
  - Setze den erforderlichen Input mit `fixture.componentRef.setInput('book', book){:ts}`.
  - Rendere das Template mit `fixture.detectChanges(){:ts}`.

---

- **Titel testen** `it('should display the book title', ...){:ts}`: Frage das `<h3>{:html}` mit `querySelector{:ts}` ab und prüfe, dass sein `textContent{:ts}` den Titel enthält.
- **Autor testen** `it('should display the book author', ...){:ts}`: Dasselbe für das `<h4>{:html}`.

Führe `npx nx test feature-books{:bash}` aus. Beide Tests müssen grün werden.
