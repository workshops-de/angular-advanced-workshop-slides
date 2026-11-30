- **Zeitmaschine installieren** Schreibe einen Helper, der die Uhr fälscht und die echte wiederherstellt, wenn der Test beendet ist. `onTestFinished(){:ts}` läuft auch dann, wenn der Test fehlschlägt, sodass die gefälschte Uhr nie in andere Tests gelangt. Rufe den Helper **vor** dem Rendern auf, weil der Timer im Konstruktor von `App{:ts}` startet.

```ts
// apps/bookmonkey-client/src/app/app-greeting.spec.ts
import { provideRouter } from '@angular/router';
import { onTestFinished } from 'vitest';
import { render } from 'vitest-browser-angular';

import { App } from './app';

function setUpTimeMachine() {
  vi.useFakeTimers();
  onTestFinished(() => {
    vi.useRealTimers();
  });
}
```

---

- **Durch die Zeit reisen** `advanceTimersByTimeAsync(){:ts}` bewegt die gefälschte Uhr vorwärts und lässt ausstehende Promises abschließen. Ergänze `provideRouter([]){:ts}`, da die App ein Router-Outlet enthält.

```ts
describe('App greeting', () => {
  it('greets the attendee after 6 seconds', async () => {
    setUpTimeMachine();

    const screen = await render(App, { providers: [provideRouter([])] });
    const heading = screen.getByRole('heading', { level: 1 });

    await expect.element(heading).not.toHaveTextContent('Hello');

    await vi.advanceTimersByTimeAsync(5999);
    await expect.element(heading).not.toHaveTextContent('Hello');

    await vi.advanceTimersByTimeAsync(1);
    await expect.element(heading).toHaveTextContent('Hello Angularian');
  });
});
```

---

- **Das Warten überspringen** Mit `nextTimerAsync{:ts}` springt die gefälschte Uhr zum nächsten ausstehenden Timer, sobald der Test wartet. Du musst die Verzögerung nicht kennen. Stelle die echte Uhr wieder mit `onTestFinished(){:ts}` her.

```ts
function setUpFastForward() {
  vi.useFakeTimers().setTimerTickMode('nextTimerAsync');
  onTestFinished(() => {
    vi.useRealTimers();
  });
}

it('greets the attendee without guessing the time', async () => {
  setUpFastForward();

  const screen = await render(App, { providers: [provideRouter([])] });

  await expect.element(screen.getByRole('heading', { level: 1 })).toHaveTextContent('Hello Angularian');
});
```
