- **Book Card** `render(){:ts}` gibt `locator{:ts}` zurück, der innerhalb der Komponente abfragt.

```ts
// book-card.template.spec.ts
import { render } from 'vitest-browser-angular';

function renderBookCard() {
  return render(BookCard, { inputs: { book }, providers: [BookMarkerStore] });
}

it('should display the book title', async () => {
  const { locator: root } = await renderBookCard();

  await expect.element(root.getByRole('heading', { level: 3 })).toHaveTextContent(book.title);
});
```

---

- **Suche** Verwende `screen{:ts}` für die Abfragen.

```ts
// books-page-search.spec.ts
function renderBooksPage() {
  const booksClient = { list: () => of([mobyDick, friends]) };

  return render(BooksPage, {
    providers: [provideRouter([]), { provide: BooksClient, useValue: booksClient }]
  });
}

it('keeps only the books matching the search term', async () => {
  const screen = await renderBooksPage();

  await screen.getByRole('searchbox').fill('Moby');

  await expect.element(screen.getByRole('heading', { level: 3, name: mobyDick.title })).toBeVisible();
});
```

---

- **Navigation** `withRouting{:ts}` ersetzt `provideRouter(){:ts}` und den `RouterTestingHarness{:ts}`.

```ts
// book-navigation.spec.ts
function renderBooksPage() {
  return render(BooksPage, {
    withRouting: { routes: bookRoutes, initialRoute: '/' },
    providers: [{ provide: BooksClient, useValue: { list: () => of([mobyDick]) } }]
  });
}

it('opens the detail page when clicking "More" on a book card', async () => {
  const screen = await renderBooksPage();

  await screen.getByRole('link', { name: 'More' }).click();

  await expect.poll(() => screen.router.url).toBe(`/detail/${mobyDick.isbn}`);
  await expect
    .element(screen.getByRole('heading', { level: 1, name: mobyDick.title }))
    .toBeVisible();
});
```
