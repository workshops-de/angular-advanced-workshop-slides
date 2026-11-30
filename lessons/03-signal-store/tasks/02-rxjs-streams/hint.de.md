- **`list` im `BooksClient` ergänzen** Ein einfaches `http.get{:ts}` auf eine statische URL genügt. Eine Runtime-Konfiguration ist nicht nötig.

```ts
const BOOKS_API_URL = 'http://localhost:4730';

list(): Observable<Book[]> {
  return this.http
    .get<unknown>(`${BOOKS_API_URL}/books`, {
      params: { _start: 0, _end: 15, _sort: 'createdAt', _order: 'desc' }
    })
    .pipe(map(books => v.parse(BooksCollectionSchema, books)));
}
```

---

- **State erweitern und `loadBooks` ergänzen** `rxMethod{:ts}` macht aus einer Stream-Pipeline eine Methode. `tapResponse{:ts}` verarbeitet das Ergebnis, ohne den Stream bei Fehlern zu beenden.

```ts
import { inject } from '@angular/core';
import { tapResponse } from '@ngrx/operators';
import { patchState, signalStore, withMethods, withState } from '@ngrx/signals';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { pipe, switchMap, tap } from 'rxjs';

export const BookStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods((store, booksClient = inject(BooksClient)) => ({
    loadBooks: rxMethod<void>(
      pipe(
        tap(() => patchState(store, { isLoading: true })),
        switchMap(() =>
          booksClient.list().pipe(
            tapResponse({
              next: books => patchState(store, { books, isLoading: false }),
              error: () => patchState(store, { isLoading: false })
            })
          )
        )
      )
    )
  }))
);
```

---

- **Laden von der Seite aus anstoßen**

```ts
export class BooksPage implements OnInit {
  store = inject(BookStore);

  ngOnInit() {
    this.store.loadBooks();
  }
}
```

```html
@if (store.isLoading()) {
<p>Loading books...</p>
}
```
