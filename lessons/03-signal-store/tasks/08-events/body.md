So far the components called store methods. The Events plugin works like Redux: a view dispatches an event, reducers update the state, event handlers run side effects. The `BookSearchPage{:ts}` (route _/books/search_) is already prepared. You build the store behind it.

- **Define the events** Create `book-search.events.ts` with `eventGroup{:ts}` from `@ngrx/signals/events`:
  - `searchQueryUpdated{:ts}` with `{ query: string }{:ts}`
  - `searchSucceeded{:ts}` with `Book[]{:ts}`
  - `searchFailed{:ts}` with `string{:ts}`

---

- **Build `BookSearchStore`** Create `book-search.store.ts` with state `books{:ts}` and `isLoading{:ts}`.
  - `withReducer{:ts}`: the query sets `isLoading: true{:ts}`, success stores the books, failure resets `isLoading{:ts}`
  - `withEventHandlers{:ts}`: listen to `searchQueryUpdated{:ts}`, call `BooksClient.search(){:ts}` and map the result with `mapResponse{:ts}` to `searchSucceeded{:ts}` or `searchFailed{:ts}`. Log errors with `console.error{:ts}`.

---

- **Connect the page** Provide the store in `BookSearchPage{:ts}` and create the dispatcher with `injectDispatch(bookSearchEvents){:ts}`. Dispatch `searchQueryUpdated({ query }){:ts}` in `search(){:ts}` and replace the placeholder signals `books{:ts}` and `isLoading{:ts}` with `store.books(){:ts}` and `store.isLoading(){:ts}`.
