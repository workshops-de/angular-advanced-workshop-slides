- **Den Host initialisieren** Führe den Generator aus. Das Paket ist bereits installiert, es muss nichts weiter ergänzt werden.

```sh
npx nx g @angular-architects/native-federation:init --project bookmonkey-client --port 4200 --type dynamic-host
```

Der Generator verschiebt die alte `main.ts` nach `bootstrap.ts`, stellt `build` und `serve` in der `project.json` auf den Federation-Builder um und erstellt `federation.config.mjs`, `tsconfig.federation.json` und `public/federation.manifest.json`.

---

- **Den Remote registrieren** Der Remote läuft auf Port 4201.

```json
// apps/bookmonkey-client/public/federation.manifest.json
{
  "rating": "http://localhost:4201/remoteEntry.json"
}
```

---

- **Den Loader injizierbar machen** Der Token liegt in der Library `core`, sodass jede Feature-Library ihn injizieren kann.

```ts
// libs/core/src/lib/remote/remote-module-loader.ts
import { InjectionToken } from '@angular/core';

export type RemoteModuleLoader = <T = unknown>(remoteName: string, exposedModule: string) => Promise<T>;

export const REMOTE_MODULE_LOADER = new InjectionToken<RemoteModuleLoader>('REMOTE_MODULE_LOADER');
```

```ts
// libs/core/src/index.ts
export { REMOTE_MODULE_LOADER } from './lib/remote/remote-module-loader';
export type { RemoteModuleLoader } from './lib/remote/remote-module-loader';
```

`main.ts` wartet auf `initFederation(){:ts}` und reicht den Loader weiter:

```ts
// apps/bookmonkey-client/src/main.ts
import { initFederation } from '@angular-architects/native-federation';

async function main() {
  const { loadRemoteModule } = await initFederation('federation.manifest.json', {
    hostRemoteEntry: { url: './remoteEntry.json' }
  });
  const { bootstrap } = await import('./bootstrap');
  await bootstrap(loadRemoteModule);
}

main().catch(err => console.error(err));
```

```ts
// apps/bookmonkey-client/src/bootstrap.ts
import { registerLocaleData } from '@angular/common';
import localeDe from '@angular/common/locales/de';
import { bootstrapApplication } from '@angular/platform-browser';
import { REMOTE_MODULE_LOADER, RemoteModuleLoader } from '@bookmonkey/core';
import { App } from './app/app';
import { appConfig } from './app/app.config';

registerLocaleData(localeDe);

export function bootstrap(loadRemoteModule: RemoteModuleLoader) {
  return bootstrapApplication(App, {
    ...appConfig,
    providers: [...appConfig.providers, { provide: REMOTE_MODULE_LOADER, useValue: loadRemoteModule }]
  }).catch(err => console.error(err));
}
```

---

- **Den Host zum Laufen bringen** Beide Korrekturen gehören in die Federation-Konfiguration des Hosts. `skip{:ts}` hält ein Paket aus dem Sharing heraus, `shareAngularLocales(){:ts}` nimmt die Locale-Daten in die Import Map auf.

```js
// apps/bookmonkey-client/federation.config.mjs
import {
  withNativeFederation,
  fromPackageJson,
  shareAngularLocales
} from '@angular-architects/native-federation/config';

export default withNativeFederation({
  name: 'bookmonkey-client',

  shared: fromPackageJson({
    singleton: true,
    strictVersion: true,
    requiredVersion: 'auto',
    build: 'package'
  })
    .patch(['@angular/*'], { includeSecondaries: { keepAll: true } })
    .override(shareAngularLocales(['de'])),

  skip: [
    'rxjs/ajax',
    'rxjs/fetch',
    'rxjs/testing',
    'rxjs/webSocket',
    '@angular/cdk/schematics'
  ]

  // features: { ... } stays as generated
});
```

Änderungen an der `federation.config.mjs` werden nur beim Start des Servers gelesen. Starte `nx serve{:bash}` nach dem Bearbeiten neu.
