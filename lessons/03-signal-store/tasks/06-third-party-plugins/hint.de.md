## withDevtools

`withDevtools` verbindet den Signal Store mit den Redux DevTools, sodass du State und Actions untersuchen kannst:

```ts
import { withDevtools } from '@angular-architects/ngrx-toolkit';

export const BookStore = signalStore({ providedIn: 'root' }, withBooks(), withDevtools('books'));
```

Die Erweiterungen werden aktiviert, sobald du die DevTools öffnest und den Tab „NgRx Signal Store" auswählst.

Siehe [NgRx Toolkit — withDevtools](https://ngrx-toolkit.angulararchitects.io/docs/with-devtools).

## withImmutableState

`withImmutableState` ersetzt `withState` und blockiert direkte Mutationen:

```ts
import { withImmutableState } from '@angular-architects/ngrx-toolkit';

// In withBooks(), replace withState(initialState) with:
withImmutableState(initialState),
```

Mutationen über `patchState`, Template-Bindings oder direkte Änderungen am Objekt werfen in der Entwicklung einen Laufzeitfehler.

Siehe [NgRx Toolkit — withImmutableState](https://ngrx-toolkit.angulararchitects.io/docs/with-immutable-state).
