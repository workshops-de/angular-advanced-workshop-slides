- **Den Unterschied kennen** Ein schneller Check für jede Komponente: Nimm sie dir gedanklich aus ihrer Seite heraus. Kannst du sie mit Testdaten und ohne Services rendern? Dann ist sie eine Presentational Component.

---

- **Komponenten untersuchen** Suche in jeder Komponentendatei nach diesen Aufrufen.

```ts
// container: gets its data itself
private booksClient = inject(BooksClient);

// presentational: gets data from outside
book = input.required<Book>();
```

---

- **Einordnen** Erwartetes Ergebnis für die ersten vier Komponenten:
  - `BooksPage`: Container. Sie injiziert den Client und lädt die Bücher.
  - `BookCard`: Presentational. Sie hat nur `input(){:ts}` und rendert ein Buch.
  - `BookDetailPage`: Container. Sie injiziert einen Service und liest den Route-Input.
  - `BookDetail`: Presentational. Sie rendert das Buch, das sie erhält.

---

- **Mischformen finden** Die Formulare zum Anlegen und Bearbeiten sind gute Kandidaten. Ein Formular, das einen Service zum Speichern des Buchs injiziert, hat zwei Aufgaben: Es rendert das Formular und spricht mit dem Backend. Verlagere das Speichern in die Seite, die das Formular enthält, und gib dem Formular ein `output(){:ts}` für den abgesendeten Wert.

---

- **In der Gruppe diskutieren** Typische Antwort: Seiten sind Container und liegen neben der Route ihres Features. Presentational Components wie `BookCard` hängen von nichts ab. Sie sind daher die ersten Kandidaten für einen gemeinsamen `ui`-Bereich, der später in dieser Lektion folgt.
