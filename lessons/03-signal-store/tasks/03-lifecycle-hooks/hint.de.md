- **`withHooks` ergänzen** Der Hook erhält den Store, daher stehen alle Methoden zur Verfügung.

```ts
import { withHooks } from '@ngrx/signals';

export const BookStore = signalStore(
  { providedIn: 'root' },
  withState(initialState),
  withMethods(/* ... */),
  withHooks({
    onInit(store) {
      store.loadBooks();
    }
  })
);
```

---

- **Seite aufräumen** Lösche das Interface `OnInit{:ts}`, die Methode `ngOnInit(){:ts}` und den zugehörigen Import. Es genügt, den Store zu injizieren.
