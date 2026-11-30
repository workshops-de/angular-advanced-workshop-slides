Bisher haben die Komponenten Store-Methoden aufgerufen. Das Events-Plugin funktioniert wie Redux: Eine View sendet ein Event (Dispatch), Reducer aktualisieren den State, Event-Handler führen Seiteneffekte aus. Die `BookSearchPage{:ts}` (Route _/books/search_) ist bereits vorbereitet. Du baust den Store dahinter.

- **Events definieren** Erstelle `book-search.events.ts` mit `eventGroup{:ts}` aus `@ngrx/signals/events`:
  - `searchQueryUpdated{:ts}` mit `{ query: string }{:ts}`
  - `searchSucceeded{:ts}` mit `Book[]{:ts}`
  - `searchFailed{:ts}` mit `string{:ts}`

---

- **`BookSearchStore` bauen** Erstelle `book-search.store.ts` mit dem State `books{:ts}` und `isLoading{:ts}`.
  - `withReducer{:ts}`: Die Suchanfrage setzt `isLoading: true{:ts}`, bei Erfolg werden die Bücher gespeichert, bei einem Fehler wird `isLoading{:ts}` zurückgesetzt.
  - `withEventHandlers{:ts}`: Höre auf `searchQueryUpdated{:ts}`, rufe `BooksClient.search(){:ts}` auf und bilde das Ergebnis mit `mapResponse{:ts}` auf `searchSucceeded{:ts}` oder `searchFailed{:ts}` ab. Protokolliere Fehler mit `console.error{:ts}`.

---

- **Seite anbinden** Stelle den Store in `BookSearchPage{:ts}` bereit und erzeuge den Dispatcher mit `injectDispatch(bookSearchEvents){:ts}`. Sende in `search(){:ts}` `searchQueryUpdated({ query }){:ts}` und ersetze die Platzhalter-Signale `books{:ts}` und `isLoading{:ts}` durch `store.books(){:ts}` und `store.isLoading(){:ts}`.
