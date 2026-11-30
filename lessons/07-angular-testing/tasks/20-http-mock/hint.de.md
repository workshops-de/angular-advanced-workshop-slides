- **`TestBed{:ts}` konfigurieren** `BooksClient{:ts}` ruft eine statische URL auf, daher werden nur die HTTP-Provider benötigt.

```ts
// books-client.parse.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { Book } from './book';
import { BooksClient } from './books-client';

describe('BooksClient list()', () => {
  let booksClient: BooksClient;
  let httpMock: HttpTestingController;

  const mobyDick: Book = {
    id: 'a1b76e0a-6f19-4c9c-9d3e-1b7f5e2a1c7c',
    isbn: '978-3-16-148410-0',
    title: 'Moby Dick',
    author: 'Herman Melville'
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),
        provideHttpClientTesting()
      ]
    });

    booksClient = TestBed.inject(BooksClient);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });
});
```

---

- **Den Erfolgsfall testen** `flush(){:ts}` löst das Observable synchron auf, daher ist kein `await{:ts}` nötig. Ordne die Anfrage mit einer Funktion über `url{:ts}` zu, damit ein Query-String den Test nicht bricht.

```ts
it('loads books via GET', () => {
  let books: Book[] | undefined;
  booksClient.list().subscribe(result => (books = result));

  const req = httpMock.expectOne(r => r.url === 'http://localhost:4730/books');
  expect(req.request.method).toBe('GET');
  req.flush([mobyDick]);

  expect(books).toEqual([mobyDick]);
});
```

---

- **Den Fehlerfall testen** Die Schema-Prüfung läuft innerhalb von `list(){:ts}`. Eine ungültige `id{:ts}` lässt sie einen Fehler werfen, und das Observable meldet einen Fehler.

```ts
it('fails when the response violates the book schema', () => {
  let error: unknown;
  booksClient.list().subscribe({ error: err => (error = err) });

  const invalidBook = { ...mobyDick, id: 'not-a-uuid' };
  httpMock.expectOne(r => r.url === 'http://localhost:4730/books').flush([invalidBook]);

  expect(error).toBeInstanceOf(Error);
});
```
