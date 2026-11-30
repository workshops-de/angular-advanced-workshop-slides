Erstelle den ersten NgRx Signal Store für das Books-Feature und lass die Books-Seite ihre Liste aus dem Store lesen. `@ngrx/signals` ist bereits installiert.

- **Store erstellen** Füge `libs/feature-books/src/lib/state/book-store.ts` hinzu. Definiere einen State-Typ mit einem `books{:ts}`-Array, das leer startet, und erstelle `BookStore{:ts}` mit `signalStore{:ts}` und `withState{:ts}`. Stelle ihn in `root` bereit.

---

- **Store in der Books-Seite verwenden** Injiziere `BookStore{:ts}` in `BooksPage{:ts}` und bilde die gefilterte Liste aus `store.books(){:ts}` statt aus der Resource.

> **Hinweis:** Die Liste bleibt vorerst leer, weil nichts den Store befüllt. Die nächsten Aufgaben laden die Daten.
