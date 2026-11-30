Ergänze Unterstützung für Redux DevTools und erzwinge unveränderlichen (immutable) State mit Plugins aus `@angular-architects/ngrx-toolkit`. Du untersuchst den Store-State im Browser und schützt dich vor versehentlichen Mutationen. Weitere Signal-Store-Features (Pagination, Filterung, Route-Synchronisierung und mehr) findest du außerdem in [NgRx Traits](https://ngrx-traits.dev/).

- **Redux DevTools zum Store hinzufügen** Importiere in `state/book-store.ts` `withDevtools` aus `@angular-architects/ngrx-toolkit` und füge es der Store-Konfiguration mit einem Namen hinzu (z. B. `'books'`).

---

- **Immutable State im Plugin erzwingen** Ersetze in `state/plugins/with-books.ts` `withState` durch `withImmutableState` aus `@angular-architects/ngrx-toolkit`. Das schützt den Store vor unbeabsichtigten Mutationen und wirft zur Laufzeit einen Fehler, wenn der State mutiert wird.

---

**Installiere die Browser-Erweiterung [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)**, um State und Actions des Stores zu untersuchen und per Time-Travel durch die Änderungen zu navigieren.

---

## Bonus: Vereinfachen mit NgRx Traits

Mit `withRoute` aus [NgRx Traits](https://ngrx-traits.dev/) kannst du die Verarbeitung von Route-Parametern in Store und Komponente vereinfachen. Statt `ActivatedRoute` manuell zu injizieren und Parameter zu abonnieren, bildest du mit `withRoute` Route-Parameter, Query-Parameter oder Route-Daten auf berechnete Signale im Store ab. Beispiele findest du in der [withRoute-Dokumentation](https://ngrx-traits.dev/docs/traits/with-route).
