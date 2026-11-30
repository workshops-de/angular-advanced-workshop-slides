Lies den Code des Book-Features und ordne seine Komponenten in _Presentational_ und _Container_ Components ein. In dieser Aufgabe änderst du keinen Code.

- **Den Unterschied kennen** Eine Container Component weiß, woher die Daten kommen: Sie injiziert Services oder Stores, lädt Daten und verarbeitet Ergebnisse. Eine Presentational Component erhält Daten ausschließlich über `input(){:ts}` und meldet Benutzeraktionen über `output(){:ts}`. Sie weiß nicht, wer sie verwendet.

---

- **Komponenten untersuchen** Öffne die Ordner in `projects/bookmonkey-client/src/app/books/`. Prüfe bei jeder Komponente drei Dinge: Ruft sie `inject(){:ts}` auf? Deklariert sie `input(){:ts}` oder `output(){:ts}`? Und was rendert ihr Template?

---

- **Einordnen** Halte für jede Komponente fest, ob sie eine Container oder eine Presentational Component ist. Beginne mit `BooksPage`, `BookCard`, `BookDetailPage` und `BookDetail`.

---

- **Mischformen finden** Einige Komponenten passen nicht sauber in eine Kategorie. Finde eine, die sowohl `inject(){:ts}` als auch `input(){:ts}` verwendet, und überlege, was du auslagern würdest, damit sie eine Presentational Component wird.

---

- **In der Gruppe diskutieren** Wo gehören Container Components in einem Feature-Ordner hin, und wo die Presentational Components? Überlege, welche davon du in einem anderen Feature wiederverwenden könntest.
