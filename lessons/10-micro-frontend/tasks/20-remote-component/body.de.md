Der Host ist bereit. Jetzt lädst du die `Rating`-Komponente des Remotes zur Laufzeit und zeigst sie auf der Buchdetailseite an. Der Remote stellt sie als `./Rating` bereit. Host und Remote teilen sich Angular als Singleton, sodass der Host die Komponente wie eine eigene rendern kann.

---

- **Wrapper-Komponente erstellen** `RemoteRating{:ts}` in `libs/feature-books/src/lib/remote-rating/remote-rating.ts` mit dem Selektor `app-remote-rating`.
  - Injiziere den `REMOTE_MODULE_LOADER{:ts}`, den du in der letzten Aufgabe erstellt hast.
  - Gib ihr ein `value = model(0){:ts}`, sodass eine übergeordnete Komponente sich per `[(value)]{:html}` daran binden kann.

---

- **Das Modul laden** Verwende eine `resource(){:ts}`, deren `loader{:ts}` den Loader mit dem Remote-Namen `rating` und dem bereitgestellten Modul `./Rating` aufruft. Das Ergebnis enthält die exportierte Klasse `Rating{:ts}`. Beschreibe ihre Form mit einem kleinen Typ und importiere nichts aus `apps/rating`.

---

- **Die geladene Komponente rendern** Die Klasse ist erst zur Laufzeit bekannt, das Template kann ihren Selektor daher nicht verwenden.
  - Lege einen `<ng-container #host>{:html}` ins Template und lies ihn mit `viewChild.required(){:ts}` als `ViewContainerRef{:ts}` aus.
  - Erzeuge die Komponente in einem `effect(){:ts}` mit `createComponent(){:ts}`, sobald die Resource einen Wert hat.
  - Verbinde `value` deiner Wrapper-Komponente mit dem `value`-Model des Remotes, indem du `twoWayBinding(){:ts}` in der Option `bindings{:ts}` verwendest.

---

- **Einen fehlenden Remote behandeln** Was passiert, wenn der Remote nicht läuft? Zeige _The rating is currently not available._ und währenddessen einen Ladehinweis an. Beachte, dass `value(){:ts}` einer Resource im Fehlerzustand einen Fehler wirft. Sichere es daher mit `hasValue(){:ts}` ab.

---

- **Auf der Detailseite verwenden** Füge `<app-remote-rating>{:html}` unterhalb des Buchs in `BookDetailPage{:ts}` ein und binde es per `[(value)]{:html}` an ein lokales `rating = signal(0){:ts}`. Die Bewertung wird noch nirgends gespeichert.

---

- **Den bestehenden Test reparieren** `book-navigation.spec.ts` rendert die Detailseite und schlägt jetzt fehl, weil niemand `REMOTE_MODULE_LOADER{:ts}` bereitstellt. Stelle einen Loader bereit, der nie abgeschlossen wird, denn dieser Test dreht sich um Navigation. Ergänze eine Spec für `RemoteRating{:ts}`, die den Hinweis prüft, wenn der Loader abgelehnt wird (reject).

---

Starte Remote und Host in zwei Terminals (`npx nx serve rating{:bash}` und `npx nx serve bookmonkey-client{:bash}`), öffne ein Buch und klicke auf die Sterne. Stoppe dann den Remote und lade die Seite neu: Das Buch wird weiterhin angezeigt, nur die Bewertung wird durch den Hinweis ersetzt.
