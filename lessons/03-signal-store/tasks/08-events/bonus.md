Events are not bound to a single store: every store that is in scope can react to them. Use this to keep the `BookStore{:ts}` up to date with what the search finds.

- **Listen in the `BookStore`** Extend `withBooks(){:ts}` with a `withReducer{:ts}` that handles `bookSearchEvents.searchSucceeded{:ts}`. A reducer may return an entity updater, so you do not need `patchState{:ts}`.

---

- **Upsert the found books** Return `upsertEntities(books, bookConfig){:ts}` from the reducer. Books that are already known get updated, new ones are added.

```ts
withReducer(
  on(bookSearchEvents.searchSucceeded, ({ payload: books }) => upsertEntities(books, bookConfig))
)
```

---

- **Check the result** Search for a book that is not in the first 15 results of the list, then open the books page. The book must show up there without a further request.
