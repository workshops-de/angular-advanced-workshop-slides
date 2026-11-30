- **Feature erstellen und Logik verschieben**

```ts
// state/plugins/with-books.ts
export function withBooks() {
  return signalStoreFeature(
    withState(initialState),
    withComputed(/* ... */),
    withMethods(/* ... */),
    withHooks(/* ... */)
  );
}
```

---

- **Store vereinfachen**

```ts
// state/book-store.ts
import { signalStore } from '@ngrx/signals';
import { withBooks } from './plugins/with-books';

export const BookStore = signalStore({ providedIn: 'root' }, withBooks());
```
