- **Nx initialisieren** Beantworte die Fragen von `nx init{:bash}` so: cachebare Operationen `build,test`, kein Nx Cloud, keine Plugins. Nx listet nur Targets auf, die existieren. Da der Workspace noch kein `lint`-Target hat, kann es nicht ausgewählt werden. Nx erkennt den Angular-CLI-Workspace und wandelt ihn um.

```bash
npx nx init
```

---

- **Ergebnis lesen** Das solltest du finden:
  - `angular.json` ist verschwunden. Jede App hat eine `project.json` mit ihren Targets.
  - `nx.json` enthält die `targetDefaults`. Mit `"cache": true` wird ein Target cachebar.
  - Die Scripts in der `package.json` rufen `nx build`, `nx test` und so weiter statt `ng` auf.

```json
// nx.json
{
  "targetDefaults": {
    "build": { "cache": true, "dependsOn": ["^build"] },
    "test": { "cache": true }
  }
}
```

---

- **Apps verschieben** Verschiebe ein Projekt nach dem anderen. Der Generator verschiebt die Dateien und aktualisiert die `project.json`.

```bash
npx nx g @nx/workspace:move --projectName=bookmonkey-client --destination=apps/bookmonkey-client
npx nx g @nx/workspace:move --projectName=rating --destination=apps/rating
```

---

- **Übrige Pfade korrigieren** Ersetze an diesen Stellen `projects/` durch `apps/`.

```json
// tsconfig.json
"paths": {
  "@workshop-support": ["./apps/bookmonkey-client/src/app/workshop-support/public_api.ts"]
}
```

Diese Datei gehört zum Micro-Frontend-Setup von `rating`. Wir steigen später in der Lektion zu Micro Frontends tiefer ein. Im Moment braucht sie nur den neuen Pfad.

```js
// apps/rating/federation.config.mjs
'./Rating': './apps/rating/src/app/rating/rating.ts'
```

Vitest sucht `tsconfig.spec.json` im Wurzelverzeichnis des Workspaces. Verweise das Angular-Plugin auf die Datei, die neben der Konfiguration liegt.

```ts
// apps/bookmonkey-client/vite.config.mts
import { join } from 'node:path';

export default defineConfig(({ mode }) => ({
  plugins: [angular({ tsconfig: join(__dirname, 'tsconfig.spec.json') }), viteTsConfigPaths()],
  // ...
}));
```

---

- **Graph und Cache prüfen** Nach dem zweiten Lauf zeigt die Ausgabe für beide Tasks `[local cache]` und `Cache: 2/2 hit (100%)`.

```bash
npx nx graph
npx nx run-many -t build
npx nx run-many -t build
```
