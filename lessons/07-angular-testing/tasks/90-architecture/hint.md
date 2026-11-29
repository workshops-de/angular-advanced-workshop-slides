- **Create the library**

```bash
npm run task:create-architecture-lib
```

The script removes the sample component and the path alias, because the library imports no code, it only reads files. In `libs/architecture-tests/vite.config.mts` the tests run with `environment: 'node'{:ts}` and without a `browser{:ts}` block.

---

- **Write two tests** `nx test` starts in the project folder, so the `tsconfig` path starts with `../../`. The folder patterns are relative to the workspace root.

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

- **Cache the test**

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
