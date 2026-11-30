- **Store erstellen** `signalStore{:ts}` nimmt zuerst eine optionale Konfiguration entgegen. Mit `providedIn: 'root'{:ts}` ist er überall verfügbar.

```ts
// libs/feature-books/src/lib/state/book-store.ts
import { signalStore, withState } from '@ngrx/signals';
import { Book } from '../book';

type BookStoreState = {
  books: Book[];
};

const initialState: BookStoreState = {
  books: []
};

export const BookStore = signalStore({ providedIn: 'root' }, withState(initialState));
```

---

- **Store in der Books-Seite verwenden** Jede State-Eigenschaft wird zu einem Signal am Store.

```ts
// books-page.ts
store = inject(BookStore);

booksComputed = computed(() => {
  const markTerm = this.bookMarkerStore.markTerm();
  const books = this.store.books();

  return books.filter(book => bookMatches(book, markTerm));
});
```
