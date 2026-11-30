Verwalte die Bücher als Entities. Lies zuerst den [Leitfaden zum Entity Management im NgRx Signal Store](https://ngrx.io/guide/signals/signal-store/entity-management) und refaktoriere dann `withBooks(){:ts}`.

- **Dokumentation lesen** Informiere dich über `withEntities{:ts}`, `setAllEntities{:ts}`, `removeEntity{:ts}` und `entityConfig{:ts}`.

---

- **`books`-State ersetzen** Entferne in `state/plugins/with-books.ts` `books{:ts}` aus dem State. Erstelle eine `entityConfig{:ts}` für `Book{:ts}` mit dem Collection-Namen `'book'{:ts}` und einer `selectId{:ts}`, die die ISBN zurückgibt. Ergänze `withEntities(bookConfig){:ts}`.

---

- **`loadBooks` und `currentBook` anpassen** Ersetze die Bücher in `loadBooks{:ts}` mit `setAllEntities{:ts}`. Lass `currentBook{:ts}` aus `bookEntityMap(){:ts}` lesen.

---

- **`removeBook` ergänzen** Füge eine `rxMethod{:ts}` hinzu, die `BooksClient.delete(){:ts}` aufruft und danach die Entity mit `removeEntity{:ts}` entfernt. Verwende sie in `BooksPage.deleteBook(){:ts}`.

---

- **Seite anpassen** Verwende `store.bookEntities(){:ts}` statt `store.books(){:ts}`.
