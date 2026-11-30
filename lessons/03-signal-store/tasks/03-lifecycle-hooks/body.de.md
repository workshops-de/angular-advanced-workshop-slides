Verlagere den ersten Aufruf von `loadBooks(){:ts}` von der Seite in den Store. Der Store lädt die Bücher, sobald er erzeugt wird.

- **`withHooks` ergänzen** Importiere `withHooks{:ts}` aus `@ngrx/signals` und rufe im `onInit{:ts}`-Hook `store.loadBooks(){:ts}` auf.

---

- **Seite aufräumen** Entferne `OnInit{:ts}`, `ngOnInit(){:ts}` und den manuellen Aufruf aus `BooksPage{:ts}`.
