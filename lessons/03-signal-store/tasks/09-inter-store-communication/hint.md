- **Listen in the `BookStore`** Add the reducer to `with-books.ts`, right after `withEntities(bookConfig){:ts}`.

```ts
// libs/feature-books/src/lib/state/plugins/with-books.ts
import { upsertEntities, withEntities } from '@ngrx/signals/entities';
import { on, withReducer } from '@ngrx/signals/events';
import { bookSearchEvents } from '../../book-search-page/book-search.events';

export function withBooks() {
  return signalStoreFeature(
    withImmutableState(initialState),
    withEntities(bookConfig),
    withReducer(
      on(bookSearchEvents.searchSucceeded, ({ payload: books }) =>
        upsertEntities(books, bookConfig)
      )
    )
    // ...
  );
}
```
