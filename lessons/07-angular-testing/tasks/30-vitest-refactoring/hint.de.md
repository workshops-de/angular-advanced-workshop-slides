- **Auf die Komponente warten**

```ts
beforeEach(async () => {
  TestBed.configureTestingModule({ providers: [BookMarkerStore] });

  fixture = TestBed.createComponent(BookCard);
  fixture.componentRef.setInput('book', book);
  await fixture.whenStable();
});
```

---

- **Pollen statt einmal prüfen** `expect.poll{:ts}` nimmt eine Funktion entgegen. Übergib den Wert, den du prüfen willst, und hänge dann den gewohnten Matcher an.

```ts
it('should display the book title', async () => {
  const title = fixture.nativeElement.querySelector('h3');

  await expect.poll(() => title.textContent).toContain(book.title);
});

it('should display the book author', async () => {
  const author = fixture.nativeElement.querySelector('h4');

  await expect.poll(() => author.textContent).toContain(book.author);
});
```
