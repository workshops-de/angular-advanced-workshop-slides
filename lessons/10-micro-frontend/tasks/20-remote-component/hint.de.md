- **Wrapper-Komponente erstellen** und **Das Modul laden** `resource(){:ts}` ruft den Loader einmal auf. Der Typ `RatingModule{:ts}` beschreibt nur, was der Host vom Remote benötigt.

```ts
// libs/feature-books/src/lib/remote-rating/remote-rating.ts
import {
  Component,
  effect,
  inject,
  model,
  resource,
  Type,
  twoWayBinding,
  viewChild,
  ViewContainerRef
} from '@angular/core';
import { REMOTE_MODULE_LOADER } from '@bookmonkey/core';

/** What the `rating` remote exposes as `./Rating`. */
type RatingModule = { Rating: Type<unknown> };

@Component({
  selector: 'app-remote-rating',
  template: `
    @if (rating.error()) {
    <p class="remote-rating-unavailable">The rating is currently not available.</p>
    } @else if (rating.isLoading()) {
    <p>Loading rating...</p>
    }
    <ng-container #host />
  `
})
export class RemoteRating {
  private readonly loadRemoteModule = inject(REMOTE_MODULE_LOADER);
  private readonly host = viewChild.required('host', { read: ViewContainerRef });

  readonly value = model(0);

  protected readonly rating = resource({
    loader: () => this.loadRemoteModule<RatingModule>('rating', './Rating')
  });
}
```

---

- **Die geladene Komponente rendern** `twoWayBinding(){:ts}` akzeptiert jedes beschreibbare Signal, auch ein `model(){:ts}`. Ohne den `hasValue(){:ts}`-Schutz wirft der `effect(){:ts}` einen Fehler, wenn der Remote nicht erreichbar ist.

```ts
// libs/feature-books/src/lib/remote-rating/remote-rating.ts (inside the class)
constructor() {
  effect(() => {
    const remote = this.rating.hasValue() ? this.rating.value() : undefined;
    if (remote) {
      this.host().createComponent(remote.Rating, {
        bindings: [twoWayBinding('value', this.value)]
      });
    }
  });
}
```

---

- **Auf der Detailseite verwenden**

```ts
// libs/feature-books/src/lib/book-detail-page/book-detail-page.ts
imports: [RouterLink, BookDetail, RemoteRating],
// ...
protected readonly rating = signal(0);
```

```html
<!-- libs/feature-books/src/lib/book-detail-page/book-detail-page.html -->
<app-book-detail [book]="book" />
<section class="book-detail-rating">
  <h2>Your rating</h2>
  <app-remote-rating [(value)]="rating" />
</section>
```

---

- **Den bestehenden Test reparieren** Ein Promise, das nie abgeschlossen wird, hält die Resource im Ladezustand.

```ts
// libs/feature-books/src/lib/book-navigation.spec.ts (in the providers of the TestBed)
{ provide: REMOTE_MODULE_LOADER, useValue: () => new Promise<never>(() => undefined) }
```

```ts
// libs/feature-books/src/lib/remote-rating/remote-rating.spec.ts
import { TestBed } from '@angular/core/testing';
import { REMOTE_MODULE_LOADER } from '@bookmonkey/core';
import { RemoteRating } from './remote-rating';

describe('RemoteRating', () => {
  it('shows a hint when the remote cannot be loaded', async () => {
    TestBed.configureTestingModule({
      providers: [
        { provide: REMOTE_MODULE_LOADER, useValue: () => Promise.reject(new Error('remote is down')) }
      ]
    });

    const fixture = TestBed.createComponent(RemoteRating);
    await fixture.whenStable();

    expect(fixture.nativeElement.textContent).toContain('currently not available');
  });
});
```
