Der Test aus der letzten Aufgabe funktioniert, hat aber Schwachstellen: `detectChanges(){:ts}` rendert _einmal_, die Prüfung läuft _einmal_, und ein Template, das sich einen Moment später aktualisiert, macht den Test instabil (flaky). Vitest und Angular bieten bessere Werkzeuge.

Refaktoriere `book-card.template.spec.ts`. Das Verhalten bleibt gleich.

---

- **Auf die Komponente warten** Ersetze `fixture.detectChanges(){:ts}` durch `await fixture.whenStable(){:ts}`. Mache den `beforeEach(){:ts}`-Callback `async{:ts}`. Das rendert das Template und wartet, bis die Komponente stabil ist.

---

- **Pollen statt einmal prüfen** Mache beide Tests zu `async{:ts}`-Funktionen und kapsle den geprüften Wert mit `expect.poll(() => ...){:ts}`. Vitest wiederholt die Prüfung, bis sie erfolgreich ist oder ein Timeout eintritt. Setze `await{:ts}` davor.

Führe `npx nx test feature-books{:bash}` aus. Vergleiche die alte und die neue Version: Welche würde ein verzögertes Rendern überstehen?
