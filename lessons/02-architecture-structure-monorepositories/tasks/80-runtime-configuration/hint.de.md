- **Konfigurationsdatei anlegen** Der Ordner `public` wird in die Build-Ausgabe kopiert, die Datei landet also als `config/books.json` neben der `index.html`.

```json
// apps/bookmonkey-client/public/config/books.json
{ "apiUrl": "http://localhost:4730" }
```

---

- **Im Slice einlesen** Das Schema liegt neben dem Service. `v.parser(){:ts}` macht daraus eine Funktion, die `httpResource(){:ts}` als `parse` akzeptiert. Eine fehlerhafte Datei versetzt die Resource in den Fehlerzustand.

```ts
// libs/feature-books/src/lib/books-config.ts
import { httpResource } from "@angular/common/http";
import { Service } from "@angular/core";
import * as v from "valibot";

export const BooksConfigSchema = v.object({
  apiUrl: v.pipe(v.string(), v.url()),
});

export type BooksConfigValue = v.InferOutput<typeof BooksConfigSchema>;

@Service()
export class BooksConfig {
  readonly resource = httpResource<BooksConfigValue>(
    () => "config/books.json",
    {
      parse: v.parser(BooksConfigSchema),
    },
  );
}
```

---

- **Im Client verwenden** `value(){:ts}` ist `undefined`, bis die Datei geladen ist. Eine Request-Funktion, die `undefined{:ts}` zurückgibt, hält ihre Resource im Leerlauf. Sie startet von selbst, sobald die Konfiguration eintrifft. Methoden, die ein `Observable` zurückgeben, kennen keinen Leerlauf-Zustand und werfen daher einen Fehler, wenn die Konfiguration fehlt.

```ts
// libs/feature-books/src/lib/books-client.ts
readonly #config = inject(BooksConfig).resource;
readonly #baseUrl = computed(() => this.#config.value()?.apiUrl);

#requireBaseUrl(): string {
  const baseUrl = this.#baseUrl();
  if (!baseUrl) {
    throw new Error('The books configuration is not loaded.');
  }
  return baseUrl;
}

getByIsbn(isbn: Signal<string>) {
  return httpResource<Book>(() => {
    const baseUrl = this.#baseUrl();
    return baseUrl ? { url: `${baseUrl}/books/${isbn()}` } : undefined;
  });
}

delete(isbn: string): Observable<void> {
  return this.http.delete<void>(`${this.#requireBaseUrl()}/books/${isbn}`);
}
```

Wende dasselbe Muster auf `getAll()`, `create()` und `update()` an.

---

- **Test reparieren** Der Client braucht nur eine `resource` mit einem `value`-Signal.

```ts
// libs/feature-books/src/lib/books-client.spec.ts
import { signal } from "@angular/core";

providers: [
  provideHttpClient(),
  provideHttpClientTesting(),
  {
    provide: BooksConfig,
    useValue: {
      resource: { value: signal({ apiUrl: "http://localhost:4730" }) },
    },
  },
];
```

---

- **Adresse ohne Build ändern** Bei einem ungültigen Wert ist die Config-Resource im Fehlerzustand und `value(){:ts}` wirft einen Fehler oder bleibt leer. Es wird keine Anfrage an das Backend gesendet. In einer Pipeline ersetzt du die Datei in der Build-Ausgabe, zum Beispiel `dist/bookmonkey-client/browser/config/books.json`.

---

- **Entscheidung festhalten** Nutze `docs/adr/0001-feature-structure.md` als Vorlage. Halte die Optionen, deine Entscheidung und die Konsequenzen fest, zum Beispiel eine zusätzliche Anfrage und eine Datei außerhalb des Typsystems.

```bash
npx nx run-many -t lint build test
git add -A
git commit -m "feat: read the api url from a runtime configuration"
```

---

- **Über die Registrierung nachdenken** `feature-books` wird in `app.routes.ts` per Lazy Loading geladen. Ein statischer Import aus `app.config.ts` würde es in das Haupt-Bundle ziehen. Nx verbietet das mit der Regel _Static imports of lazy-loaded libraries are forbidden_. Da `BooksClient` die Resource direkt liest, ist keine Registrierung in der App nötig.
