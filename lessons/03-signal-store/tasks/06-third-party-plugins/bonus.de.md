## withRoute (NgRx Traits)

Installiere NgRx Traits und nutze `withRoute`, um Route-Parameter, Query-Parameter oder Route-Daten als berechnete Signale im Store abzuleiten:

```bash
npm install @ngrx-traits/signals
```

```ts
import { withRoute } from '@ngrx-traits/signals';
import { withCalls } from '@ngrx-traits/signals';
import { withHooks } from '@ngrx-traits/signals';

const BookStore = signalStore(
  withRoute(({ params, queryParams }) => ({
    id: params['id'] as string,
    page: +(queryParams['page'] ?? 1),
  })),
  withCalls(/* ... */),
  withHooks(({ loadBook, id }) => ({
    onInit: () => loadBook(id()),
  }))
);
```

Dadurch entfallen `inject(ActivatedRoute)` und manuelle Subscriptions in der Komponente. Mehr dazu unter [withRoute](https://ngrx-traits.dev/docs/traits/with-route).
