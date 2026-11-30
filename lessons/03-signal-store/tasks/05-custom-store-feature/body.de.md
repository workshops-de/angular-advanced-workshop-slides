Lagere die Store-Logik mit `signalStoreFeature{:ts}` in ein wiederverwendbares Feature aus. Die `book-store.ts` wird zu einem schlanken Wrapper.

- **Feature erstellen** Füge `libs/feature-books/src/lib/state/plugins/with-books.ts` mit einer Funktion `withBooks(){:ts}` hinzu, die `signalStoreFeature{:ts}` zurückgibt.

---

- **Logik verschieben** Verschiebe State, Computed, Methoden und Hooks samt ihrer Imports nach `withBooks(){:ts}`.

---

- **Store vereinfachen** Reduziere `BookStore{:ts}` auf `signalStore({ providedIn: 'root' }, withBooks()){:ts}`. Die Komponenten funktionieren ohne Änderungen weiter.
