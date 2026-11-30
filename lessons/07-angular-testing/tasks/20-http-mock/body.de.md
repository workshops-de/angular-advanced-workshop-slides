Deine Tests beginnen am unteren Ende der Testpyramide: beim `BooksClient{:ts}` (`libs/feature-books/src/lib/books-client.ts`). Keine Komponente, kein Template, nur ein Service und ein **gefaktes HTTP-Backend**. Angulars `provideHttpClientTesting(){:ts}` ersetzt den echten HTTP-Handler durch einen, der nie das Netzwerk berührt. Jede Anfrage wird abgefangen, und _du_ beantwortest sie mit `HttpTestingController{:ts}`.

Führe die vorhandenen Tests einmal aus, um den Ausgangspunkt zu sehen. Ändere sie nicht, lege stattdessen eine neue Spec-Datei an:

```sh
npx nx test feature-books
```

---

- **Spec-Datei anlegen** `libs/feature-books/src/lib/books-client.parse.spec.ts` mit einem `describe('BooksClient list()', ...){:ts}`-Block und einem `Book{:ts}`-Testobjekt.

---

- **`TestBed{:ts}` konfigurieren** in einem `beforeEach(){:ts}`:
  - Stelle `provideHttpClient(){:ts}` und `provideHttpClientTesting(){:ts}` bereit.
  - Injiziere `BooksClient{:ts}` und `HttpTestingController{:ts}`.
- **Offene Anfragen prüfen** mit `httpMock.verify(){:ts}` in einem `afterEach(){:ts}`. Der Test schlägt fehl, wenn eine Anfrage nie beantwortet wurde.

---

- **Den Erfolgsfall testen** `it('loads books via GET', ...){:ts}`:
  - Rufe `list(){:ts}` auf und sammle das Ergebnis.
  - Erwarte genau eine `GET{:ts}`-Anfrage an den Books-Endpunkt (_http://localhost:4730/books_) und beantworte sie mit `flush(){:ts}`.
  - Prüfe, dass das Ergebnis den übergebenen Büchern entspricht.

---

- **Den Fehlerfall testen** `it('fails when the response violates the book schema', ...){:ts}`:
  - `list(){:ts}` validiert die Antwort gegen ein Schema. Sende ein Buch mit ungültiger `id{:ts}` (keine UUID) per `flush`.
  - Prüfe, dass das Observable mit einem Fehler endet.

Führe `npx nx test feature-books{:bash}` aus. Beide neuen Tests müssen grün werden.
