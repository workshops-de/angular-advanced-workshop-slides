- **Library erstellen**

```bash
npm run task:create-architecture-lib
```

Das Script entfernt die Beispielkomponente und den Pfad-Alias, da die Library keinen Code importiert, sondern nur Dateien liest. In `libs/architecture-tests/vite.config.mts` laufen die Tests mit `environment: 'node'{:ts}` und ohne `browser{:ts}`-Block.

---

- **Zwei Tests schreiben** `nx test` startet im Projektordner, daher beginnt der `tsconfig`-Pfad mit `../../`. Die Ordner-Muster sind relativ zum Wurzelverzeichnis des Workspaces.

```ts
// libs/architecture-tests/src/architecture.spec.ts
import { projectFiles } from 'archunit';

const tsConfig = '../../tsconfig.base.json';

describe('architecture', () => {
  it('has no circular dependencies', async () => {
    const rule = projectFiles(tsConfig).inFolder('libs/**').should().haveNoCycles();

    await expect(rule).toPassAsync();
  });

  it('feature-books does not depend on feature-dashboard', async () => {
    const rule = projectFiles(tsConfig)
      .inFolder('libs/feature-books/**')
      .shouldNot()
      .dependOnFiles()
      .inFolder('libs/feature-dashboard/**');

    await expect(rule).toPassAsync();
  });
});
```

---

- **Den Test cachen**

```json
// libs/architecture-tests/project.json
"targets": {
  "test": {
    "inputs": [
      "default",
      "{workspaceRoot}/tsconfig.base.json",
      "{workspaceRoot}/libs/**/*.ts",
      "{workspaceRoot}/apps/**/*.ts",
      "!{workspaceRoot}/libs/**/*.spec.ts",
      "!{workspaceRoot}/apps/**/*.spec.ts"
    ]
  }
}
```
