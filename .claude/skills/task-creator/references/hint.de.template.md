- **<Überschrift des Aufgabenschritts>** Technische Details zum jeweiligen Schritt, Inline-Code wird mit `input(){:ts}` oder `[content]{:html}` hervorgehoben

```ts
// <file-name.ts of the affected module>
import { Component, signal } from '@angular/core';

export class BookCard {
  customStyle = signal({ color: 'red' });
}
```

```html
<!-- <filename.html of the affected template> -->
<h4 [style]="customStyle()">{{ content().author }}</h4>
```

--- <!-- Trenner vor dem nächsten Hinweis -->

- **<Überschrift des nächsten Aufgabenschritts>** ...
