- **Vorbereitete Seite** `BookSearchPage{:ts}`, ihre Route und der Link in der Sidebar sind bereits vorhanden. `BooksClient.search(){:ts}` fragt `books?q=...` ab.

---

- **Events**

```ts
import { type } from '@ngrx/signals';
import { eventGroup } from '@ngrx/signals/events';

export const bookSearchEvents = eventGroup({
  source: 'Book Search',
  events: {
    searchQueryUpdated: type<{ query: string }>(),
    searchSucceeded: type<Book[]>(),
    searchFailed: type<string>()
  }
});
```

---

- **Store mit Reducern und Event-Handlern**

```ts
import { Events, on, withEventHandlers, withReducer } from '@ngrx/signals/events';

export const BookSearchStore = signalStore(
  withState(initialState),
  withReducer(
    on(bookSearchEvents.searchQueryUpdated, () => ({ /* loading true */  })),
    on(bookSearchEvents.searchSucceeded, ({ payload: books }) => ({ /* books & loading false */ })),
    on(bookSearchEvents.searchFailed, () => ({ /* loading false */ }))
  ),
  withEventHandlers((_store, events = inject(Events), booksClient = inject(BooksClient)) => ({
    search$: events.on(bookSearchEvents.searchQueryUpdated).pipe(
      switchMap(({ payload }) =>
        booksClient.search(payload.query).pipe(
          mapResponse({
            next: books => /* return searchSucceeded event with books  */,
            error: (error: Error) => {
              console.error(error);
              return bookSearchEvents.searchFailed(error.message);
            }
          })
        )
      )
    )
  }))
);
```

---

- **Seite anbinden**

```ts
@Component({ /* ... */ providers: [BookSearchStore] })
export class BookSearchPage {
  protected readonly store = inject(BookSearchStore);
  private readonly dispatch = injectDispatch(bookSearchEvents);

  protected search(query: string) {
    this.dispatch.searchQueryUpdated({ query });
  }
}
```

```html
@if (store.isLoading()) {
<p>Searching...</p>
}

@for (book of store.books(); track book.id) {
  <!-- ... -->
}
```
