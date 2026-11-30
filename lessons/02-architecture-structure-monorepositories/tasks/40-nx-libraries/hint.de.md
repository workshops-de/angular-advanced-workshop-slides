- **Zuschnitt planen** Nutze die Library-Kategorie als Regel: Komponenten, die eine Route besitzen, sind _feature_, einfache Komponenten sind _ui_, geteilte Services sind _core_ und reine Funktionen sind _util_.

| Library             | Inhalt                                          |
| ------------------- | ----------------------------------------------- |
| `core`              | `Notifier`, `NotificationHost`                  |
| `ui`                | `Sidebar`                                       |
| `util`              | `bookMatches`, `classifyMarkSegments`           |
| `feature-dashboard` | `Welcome`                                       |
| `feature-books`     | Seiten, Formulare, `BooksClient`, Routen von `books/` |

`NotificationHost` bleibt bei `Notifier`. Der Service erzeugt die Komponente und die Komponente injiziert den Service. Zwei getrennte Libraries würden voneinander abhängen.

---

- **Libraries generieren** Das Script ist in Node geschrieben und läuft daher auf jedem Betriebssystem. Die Quelle ist `tools/tasks/generate-libs.mjs`.

```bash
npm run task:generate-libs
```

Für jede Library führt es den Nx-Generator aus. Das ist der Befehl, den du von Hand eingeben würdest:

```bash
npx nx g @nx/angular:library --name=core --directory=libs/core \
  --importPath=@bookmonkey/core --tags=type:core --prefix=app \
  --unitTestRunner=vitest-analog --skipPackageJson --no-interactive
```

Nach dem Generator macht das Script zusätzlich Folgendes:

- Es entfernt die Beispielkomponente der Library.
- Es kopiert das Test-Setup der App und stellt die Library-Tests auf den Browser-Modus um.
- Es behält einen `@nx/vitest`-Plugin-Eintrag in der `nx.json`, der `libs/**` abdeckt.

---

- **Generator-Ausgabe prüfen** Das solltest du finden:
  - `tsconfig.base.json` ist neu. Sie enthält die `paths`. Die `tsconfig.json` im Wurzelverzeichnis erweitert sie.
  - Jede Library hat einen Alias in `paths`, zum Beispiel `@bookmonkey/core`.
  - Jede Library hat eine `project.json` mit Tags. Du nutzt sie in der nächsten Aufgabe.
  - In der `project.json` der Library gibt es kein `test`-Target. Das `@nx/vitest`-Plugin leitet es aus der `vite.config.mts` ab.

```json
// tsconfig.base.json
"paths": {
  "@bookmonkey/core": ["./libs/core/src/index.ts"],
  "@bookmonkey/feature-books": ["./libs/feature-books/src/index.ts"]
}
```

Committe die generierten Libraries, bevor du weitermachst. Das nächste Script fasst viele Dateien an. Mit diesem Commit enthält der Diff des nächsten Schritts nur das Verschieben, und du kannst jederzeit zu diesem Stand zurückkehren (dabei gehen nicht committete Änderungen verloren):

```bash
git reset --hard
```

```bash
git add -A
git commit -m "chore: generate libraries with nx"
```

---

- **Code verschieben**

```bash
npm run task:move-to-libs
```

**Windows und Linux:** Das Verschieben der Ordner schlägt fehl, wenn deine IDE eine Dateisperre darauf hält. Das ist uns bei JetBrains-IDEs (z. B. WebStorm, IntelliJ IDEA) aufgefallen. Schließe die IDE (und andere Programme, die den Projektordner überwachen), führe das Script erneut aus und öffne die IDE danach wieder. Falls das Script auf halbem Weg stehen geblieben ist, kehre zuerst zum sauberen Stand zurück (dabei gehen nicht committete Änderungen verloren):

```bash
git reset --hard
```

Das Script (`tools/tasks/move-to-libs.mjs`) nutzt `git mv{:bash}`, sodass Git die Historie behält. Außerdem:

- löscht es die ungenutzte `workshop-support/books/book.ts` und die alte `public_api.ts`
- ersetzt es die `@workshop-support`-Imports durch `@bookmonkey/util`, `@bookmonkey/ui`, `@bookmonkey/core` und `@bookmonkey/feature-dashboard`
- lädt es die Routen von `books` aus der Library:

```ts
// apps/bookmonkey-client/src/app/app.routes.ts
{
  path: 'books',
  loadChildren: () => import('@bookmonkey/feature-books').then(mod => mod.bookRoutes)
}
```

- entfernt es `@workshop-support` aus der `tsconfig.base.json`

`libs/README.md` ist die alte README von workshop-support. Sie beschreibt noch die alte Struktur. Aktualisiere sie, wenn du magst.

---

- **Prüfen und committen** Ein Commit ist ein Checkpoint. Wenn später etwas schiefgeht, kannst du dorthin zurückkehren. Prüfe, bevor du committest. Das Script hat mit `git mv{:bash}` bereits alles gestaged.

```bash
git status
git diff --staged --stat -M
git diff --staged -M -- apps
```

Worauf du achten solltest:

- Mit `-M` erkennt Git Verschiebungen. Die meisten Dateien sollten als `renamed` erscheinen, nicht als gelöscht und hinzugefügt.
- Der Diff in `apps/` sollte nur geänderte Imports und die Lazy-Route enthalten. Anderer Code hat sich nicht geändert.
- In `workshop-support/` ist nichts übrig geblieben.

Committe das Verschieben getrennt von den generierten Libraries:

```bash
git add -A
git commit -m "refactor: move code into nx libraries"
```

---

- **Public API prüfen** Alles, was nicht exportiert wird, ist privat für seine Library.

```ts
// libs/core/src/index.ts
export { Notifier } from './lib/notifications/notifier';
export type { Notification, NotificationKind } from './lib/notifications/notifier';
```

`NotificationHost` wird absichtlich nicht exportiert. `Notifier` erzeugt ihn, niemand sonst muss ihn kennen.

---

- **Ergebnis prüfen** Alle sieben Projekte müssen bauen und testen. Jede Library hat jetzt ihren eigenen Cache-Eintrag.

```bash
npx nx run-many -t build test
npx nx graph
```

Erwarteter Graph:

- `bookmonkey-client` hängt von `feature-dashboard`, `feature-books`, `ui` und `core` ab
- `feature-books` hängt von `util` ab
- `core`, `ui`, `util` und `feature-dashboard` hängen von nichts ab

Wenn ein Build mit _Cannot find module '@bookmonkey/…'_ fehlschlägt, fehlt der Alias in der `tsconfig.base.json` oder der Pfad zeigt auf eine falsche `index.ts`.
