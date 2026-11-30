- **Die Web Component erstellen** Der Injector der erzeugten Anwendung ist das, was das Custom Element braucht, um Abhängigkeiten aufzulösen.

```ts
// apps/rating/src/app/rating/rating-element.ts
import { provideBrowserGlobalErrorListeners } from '@angular/core';
import { createCustomElement } from '@angular/elements';
import { createApplication } from '@angular/platform-browser';
import { Rating } from './rating';

createApplication({ providers: [provideBrowserGlobalErrorListeners()] })
  .then(({ injector }) => {
    if (!customElements.get('rating-stars-element')) {
      customElements.define('rating-stars-element', createCustomElement(Rating, { injector }));
    }
  })
  .catch(err => console.error(err));
```

Inputs der Komponente werden zu Properties des Elements (`value`, `max`, `readonly`). Das `value`-Model wird zusätzlich zum Event `valueChange`.

---

- **Das Element bereitstellen** und **Angular nicht mehr teilen** Reguläre Ausdrücke in `skip{:ts}` treffen ganze Paketfamilien.

```js
// apps/rating/federation.config.mjs
export default withNativeFederation({
  name: 'rating',

  exposes: {
    './RatingElement': './apps/rating/src/app/rating/rating-element.ts'
  },

  // shared: ... stays as it is

  skip: [
    'rxjs/ajax',
    'rxjs/fetch',
    'rxjs/testing',
    'rxjs/webSocket',
    /^@angular\//,
    /^rxjs/
  ]
});
```

Starte `nx serve rating{:bash}` nach der Änderung der Konfiguration neu. Im Abschnitt `shared` der `remoteEntry.json` bleibt nur `tslib` übrig.

---

- **Den Tag im Host verwenden** Die Resource wartet nur, bis das Modul geladen ist, und löst deshalb zu einem einfachen `true{:ts}` auf. Der Event-Handler erhält ein `Event{:ts}` und castet es auf ein `CustomEvent{:ts}`.

```ts
// libs/feature-books/src/lib/remote-rating/remote-rating.ts
import { CUSTOM_ELEMENTS_SCHEMA, Component, inject, model, resource } from '@angular/core';
import { REMOTE_MODULE_LOADER } from '@bookmonkey/core';

@Component({
  selector: 'app-remote-rating',
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `
    @if (rating.hasValue()) {
    <rating-stars-element [value]="value()" (valueChange)="onValueChange($event)" />
    } @else if (rating.error()) {
    <p class="remote-rating-unavailable">The rating is currently not available.</p>
    } @else {
    <p>Loading rating...</p>
    }
  `
})
export class RemoteRating {
  private readonly loadRemoteModule = inject(REMOTE_MODULE_LOADER);

  readonly value = model(0);

  protected readonly rating = resource({
    loader: async () => {
      await this.loadRemoteModule('rating', './RatingElement');
      return true;
    }
  });

  protected onValueChange(event: Event): void {
    this.value.set((event as CustomEvent<number>).detail);
  }
}
```

---

- **Testen und prüfen** In einem Unit-Test registriert niemand den Tag, das Element bleibt daher ein einfaches `HTMLElement{:ts}`. Das genügt, um die Verdrahtung des Hosts zu prüfen.

```ts
// libs/feature-books/src/lib/remote-rating/remote-rating.spec.ts
function create(loader: () => Promise<unknown>) {
  TestBed.configureTestingModule({
    providers: [{ provide: REMOTE_MODULE_LOADER, useValue: loader }]
  });
  return TestBed.createComponent(RemoteRating);
}

it('renders the custom element of the remote', async () => {
  const fixture = create(() => Promise.resolve({}));
  await fixture.whenStable();

  expect(fixture.nativeElement.querySelector('rating-stars-element')).not.toBeNull();
});

it('takes over the value emitted by the custom element', async () => {
  const fixture = create(() => Promise.resolve({}));
  await fixture.whenStable();

  const element: HTMLElement = fixture.nativeElement.querySelector('rating-stars-element');
  element.dispatchEvent(new CustomEvent('valueChange', { detail: 4 }));

  expect(fixture.componentInstance.value()).toBe(4);
});
```

Führe keinen Produktions-Build (`nx build{:bash}`) aus, während `nx serve{:bash}` läuft. Beide teilen sich den Federation-Cache, und der Dev-Server schlägt dann mit _ngDevMode is not defined_ fehl. Starte die Server neu, um das zu beheben.
