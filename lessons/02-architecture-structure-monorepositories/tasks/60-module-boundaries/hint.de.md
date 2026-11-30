- **Linting einrichten** Das Script registriert das Nx-ESLint-Plugin, schreibt eine Basis-`eslint.config.mjs` ohne Boundary-Regel und versieht beide Apps mit dem Tag `type:app{:text}`.

```bash
npm run task:setup-lint
npx nx lint bookmonkey-client
```

---

- **Tags planen** Ein möglicher Zuschnitt. Abhängigkeiten zeigen nach unten, nie seitwärts zwischen Features.

| Quelle            | Darf abhängen von                                   |
| ----------------- | --------------------------------------------------- |
| `type:app`        | `type:feature`, `type:ui`, `type:core`, `type:util` |
| `type:feature`    | `type:ui`, `type:core`, `type:util`                 |
| `type:ui`         | `type:util`                                         |
| `type:core`       | `type:util`                                         |
| `type:util`       | `type:util`                                         |
| `scope:books`     | `scope:books`, `scope:shared`                       |
| `scope:dashboard` | `scope:dashboard`, `scope:shared`                   |
| `scope:shared`    | `scope:shared`                                      |

---

- **Scope-Tags ergänzen** `core`, `ui` und `util` sind shared. Die beiden Features behalten ihren eigenen Scope.

```json
// libs/core/project.json (same for libs/ui and libs/util)
"tags": ["type:core", "scope:shared"]
```

```json
// libs/feature-books/project.json
"tags": ["type:feature", "scope:books"]
```

```json
// libs/feature-dashboard/project.json
"tags": ["type:feature", "scope:dashboard"]
```

---

- **Regeln schreiben** Füge der `eslint.config.mjs` einen Block für `**/*.ts`-Dateien hinzu, vor den Basis-Blöcken am Ende.

```js
// eslint.config.mjs
{
  files: ['**/*.ts'],
  rules: {
    '@nx/enforce-module-boundaries': [
      'error',
      {
        enforceBuildableLibDependency: false,
        allow: [],
        depConstraints: [
          { sourceTag: 'type:app', onlyDependOnLibsWithTags: ['type:feature', 'type:ui', 'type:core', 'type:util'] },
          { sourceTag: 'type:feature', onlyDependOnLibsWithTags: ['type:ui', 'type:core', 'type:util'] },
          { sourceTag: 'type:ui', onlyDependOnLibsWithTags: ['type:util'] },
          { sourceTag: 'type:core', onlyDependOnLibsWithTags: ['type:util'] },
          { sourceTag: 'type:util', onlyDependOnLibsWithTags: ['type:util'] },
          { sourceTag: 'scope:shared', onlyDependOnLibsWithTags: ['scope:shared'] },
          { sourceTag: 'scope:books', onlyDependOnLibsWithTags: ['scope:books', 'scope:shared'] },
          { sourceTag: 'scope:dashboard', onlyDependOnLibsWithTags: ['scope:dashboard', 'scope:shared'] }
        ]
      }
    ]
  }
}
```

---

- **Absichtlich eine Regel verletzen** Der Lint-Fehler nennt die verletzte Tag-Regel. Entferne den Import anschließend wieder.

```ts
// libs/feature-books/src/lib/books.routes.ts
import { Welcome } from '@bookmonkey/feature-dashboard';
```

```bash
npx nx lint feature-books
```

---

- **Regeln dokumentieren** Übernimm die Tag-Tabelle von oben ins ADR und ersetze den Hinweis auf spätere Regeln durch die Aussage, dass Verstöße `nx lint` fehlschlagen lassen.

```md
## Module boundaries

Every project carries two tags. The lint rule `@nx/enforce-module-boundaries` checks them on each import.

- Dependencies point downwards only. A feature never imports another feature.
- The rules live in `eslint.config.mjs` as `depConstraints`. A new library gets a `type:` and a `scope:` tag first.
```

```bash
npx nx run-many -t lint build test
git add -A
git commit -m "feat: enforce module boundaries with nx tags"
```
