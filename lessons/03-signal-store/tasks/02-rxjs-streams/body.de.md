Lade die Bücher mit einem RxJS-Stream in den Store. Der `BooksClient` erhält eine Methode `list(){:ts}`, die ein Observable zurückgibt.

- **`list` im `BooksClient` ergänzen** Erstelle eine Methode `list(){:ts}`, die `http.get{:ts}` auf den statischen Endpunkt `http://localhost:4730/books` mit den Parametern für Paging und Sortierung aufruft. Validiere die Antwort in `map{:ts}` mit `v.parse(BooksCollectionSchema, books){:ts}`.

---

- **State erweitern** Ergänze `isLoading{:ts}` im State. Der Startwert ist `false{:ts}`.

---

- **`loadBooks` ergänzen** Erweitere den Store um `withMethods{:ts}` und eine Methode `loadBooks{:ts}`, die du mit `rxMethod{:ts}` baust. Setze `isLoading{:ts}` auf `true{:ts}`, rufe in einem `switchMap{:ts}` `BooksClient.list(){:ts}` auf und behandle Ergebnis und Fehler mit `tapResponse{:ts}` aus `@ngrx/operators`.

---

- **Laden von der Seite aus anstoßen** Implementiere `OnInit{:ts}` in `BooksPage{:ts}` und rufe `store.loadBooks(){:ts}` auf. Entferne die Resource und zeige den Ladetext mit `store.isLoading(){:ts}` an. Rufe nach dem Löschen eines Buchs `store.loadBooks(){:ts}` statt `reload(){:ts}` auf.
