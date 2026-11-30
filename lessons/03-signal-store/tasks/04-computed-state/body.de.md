Zeige die Buchdetailseite aus dem Store an. Ein berechnetes `currentBook{:ts}` findet das Buch, das zur ISBN aus der Route gehört, sodass die Seite keine eigene Anfrage braucht.

- **State erweitern und Computed ergänzen** Füge `selectedIsbn: string | null{:ts}` hinzu (Startwert: `null{:ts}`). Ergänze `withComputed{:ts}` mit `currentBook{:ts}`, das das ausgewählte Buch in `books{:ts}` nachschlägt.

---

- **`selectBook` ergänzen** Füge `withMethods{:ts}` eine Methode hinzu, die die ISBN mit `patchState{:ts}` in `selectedIsbn{:ts}` schreibt.

---

- **Detailseite refaktorieren** Entferne in `BookDetailPage{:ts}` die Resource. Stelle `book = store.currentBook{:ts}` und `isLoading = store.isLoading{:ts}` bereit. Ein `effect{:ts}` im Konstruktor ruft `store.selectBook(this.isbn()){:ts}` auf, sobald sich der Route-Parameter ändert. Rendere `book()` im Template.
