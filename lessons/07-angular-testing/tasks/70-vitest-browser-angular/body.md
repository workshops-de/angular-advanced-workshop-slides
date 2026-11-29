Your specs repeat the same ceremony: configure the `TestBed{:ts}`, create the component, set inputs, wait with `whenStable(){:ts}`, ask the `page{:ts}` for a locator. `vitest-browser-angular` (already installed) wraps all of this in one function: `render(){:ts}`.

`render(Component, options){:ts}` creates the component, sets its inputs, waits until it is stable and returns locators that are bound to it. Useful options are `inputs{:ts}`, `providers{:ts}` and `withRouting{:ts}` (routes and an initial route). The result offers `locator{:ts}` (queries inside the component) and `screen{:ts}` (queries in the whole document, for overlays).

This is a **bonus task**. Do it if you have time left. The remaining tasks do not depend on it.

---

- **Refactor the book card spec** In `book-card.template.spec.ts` replace the helper `renderBookCard(){:ts}` by `render(BookCard, { inputs: { book }, providers: [BookMarkerStore] }){:ts}` (import from `vitest-browser-angular`). Use the returned `locator{:ts}` as `root{:ts}`. `TestBed{:ts}` and `whenStable(){:ts}` are not needed anymore.

---

- **Refactor the search spec** In `books-page-search.spec.ts` render the page with `render(BooksPage, { providers }){:ts}`. Use the returned `screen{:ts}` instead of `page{:ts}` to find the heading and the search box.

---

- **Refactor the navigation spec** In `book-navigation.spec.ts` drop the `beforeEach(){:ts}` and the `RouterTestingHarness{:ts}`. Render the page with the real routes:
  - `render(BooksPage, { withRouting: { routes: bookRoutes, initialRoute: '/' }, providers }){:ts}`
  - Read the url from `screen.router.url{:ts}` instead of `TestBed.inject(Router){:ts}`.

---

- **Compare** Which version do you find easier to read? What does `render(){:ts}` hide, and when is the plain `TestBed{:ts}` the better choice?

Run `npx nx test feature-books{:bash}`.
