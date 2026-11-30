Manche Codestellen hängen von der **Zeit** ab: Die `App{:ts}` (`apps/bookmonkey-client/src/app/app.ts`) begrüßt die Teilnehmenden mit einem `setTimeout(){:ts}`. Nach 6 Sekunden ändert sich die Überschrift von _Angularian_ zu _Hello Angularian_. In einem Test willst du keine 6 Sekunden warten. Baue eine **Zeitmaschine** mit den Fake-Timern von Vitest und reise sofort in die Zukunft.

---

- **Spec-Datei anlegen** `apps/bookmonkey-client/src/app/app-greeting.spec.ts` mit einem `describe('App greeting', ...){:ts}`-Block.

---

- **Zeitmaschine installieren** Schreibe einen Helper `setUpTimeMachine(){:ts}` und rufe ihn zu Beginn jedes Tests auf:
  - Er fälscht die Uhr mit `vi.useFakeTimers(){:ts}`.
  - Er stellt die echte Uhr wieder her, wenn der Test beendet ist: `onTestFinished(() => vi.useRealTimers()){:ts}` (Import aus `vitest`). Andernfalls wirkt die gefälschte Uhr auch in anderen Tests.

---

- **App rendern** `const screen = await render(App, { providers: [provideRouter([])] }){:ts}` (`render{:ts}` aus `vitest-browser-angular`, das bereits installiert ist und in der vorherigen Bonusaufgabe vorgestellt wurde. Es erzeugt die Komponente und wartet, bis sie stabil ist). Der Timer startet im Konstruktor, die gefälschte Uhr muss also vor dem Rendern installiert sein.

---

- **Durch die Zeit reisen** `it('greets the attendee after 6 seconds', ...){:ts}`:
  - Prüfe, dass die Überschrift `h1{:html}` _Angularian_ ohne _Hello_ zeigt.
  - Springe mit `await vi.advanceTimersByTimeAsync(5999){:ts}` bis kurz vor die Frist. Die Überschrift darf sich noch nicht ändern.
  - Reise die letzte Millisekunde mit `await vi.advanceTimersByTimeAsync(1){:ts}`.
  - Prüfe mit `expect.element(screen.getByRole('heading', { level: 1 })).toHaveTextContent('Hello Angularian'){:ts}`.

---

- **Das Warten überspringen** `6000{:ts}` zu raten ist brüchig: Ändert sich die Verzögerung, bricht der Test. Lass die Uhr selbstständig zum nächsten Timer springen. Ergänze `it('greets the attendee without guessing the time', ...){:ts}`:
  - Schreibe einen zweiten Helper `setUpFastForward(){:ts}`: Fälsche die Uhr, rufe `vi.setTimerTickMode('nextTimerAsync'){:ts}` auf und stelle die echte Uhr wieder mit `onTestFinished(){:ts}` her. Rufe ihn **vor** dem Rendern auf.
  - Rendere die App und prüfe mit `expect.element(...).toHaveTextContent('Hello Angularian'){:ts}`. Ein `advanceTimersByTimeAsync(){:ts}` ist nicht nötig.
  - Das hält auch Tests mit langen Animationen oder Verzögerungen stabil und schnell.

Führe `npx nx test bookmonkey-client{:bash}` aus.
