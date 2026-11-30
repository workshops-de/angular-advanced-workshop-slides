Deine Lösung funktioniert, solange Host und Remote dieselbe **Angular-Version** verwenden, weil beide eine gemeinsame Angular-Instanz nutzen. Verpacke die Bewertung mit **Angular Elements**, und sie wird zu einer gewöhnlichen Web Component. Der Remote bringt sein eigenes Angular mit, und der Host muss nur einen Tag-Namen kennen.

---

- **Die Web Component erstellen** In `apps/rating/src/app/rating/rating-element.ts`:
  - Erzeuge eine Anwendung mit `createApplication(){:ts}` aus `@angular/platform-browser`.
  - Mache aus `Rating{:ts}` mit `createCustomElement(){:ts}` aus `@angular/elements` ein Custom Element und registriere es mit `customElements.define(){:ts}` als `rating-stars-element`.
  - Registriere den Tag nicht doppelt. Das Modul kann mehr als einmal ausgewertet werden.

---

- **Das Element bereitstellen** Stelle in `apps/rating/federation.config.mjs` `./RatingElement` statt `./Rating` bereit (`exposes`). Der Host braucht jetzt nichts anderes mehr vom Remote.

---

- **Angular nicht mehr teilen** Ergänze `@angular/*` und `rxjs` in der `skip{:ts}`-Liste des **Remotes**. Übersprungene Pakete werden nicht geteilt, der Remote bündelt seine eigene Kopie. Starte den Remote neu und sieh dir seine `remoteEntry.json` an: Welche Pakete werden noch geteilt?

---

- **Den Tag im Host verwenden** Passe `RemoteRating{:ts}` an:
  - Lade `./RatingElement`. Das Ergebnis brauchst du nicht, das Laden des Moduls registriert den Tag.
  - Rendere `<rating-stars-element>{:html}`, sobald die Resource einen Wert hat, und binde es mit `[value]{:html}` und `(valueChange){:html}`. Angular kennt den Tag nicht, erlaube ihn daher mit `CUSTOM_ELEMENTS_SCHEMA{:ts}`.
  - Das `value`-Model der Komponente sendet ein `CustomEvent{:ts}`. Der neue Wert steckt in `detail{:ts}`.
  - Entferne den `ViewContainerRef{:ts}`-Code, du brauchst ihn nicht mehr. Behalte den Hinweis für einen nicht erreichbaren Remote.

---

- **Testen und prüfen** Aktualisiere die Spec von `RemoteRating{:ts}`: Der Tag wird gerendert, sobald das Modul geladen ist, der Wert wird aus einem `valueChange`-Event übernommen, und der Hinweis erscheint, wenn das Laden fehlschlägt.

Starte Remote und Host erneut. Öffne auf einer Buchdetailseite den Network-Tab und vergleiche: Welche Angular-Chunks lädt der Remote, welche der Host? Warum interessiert den Host die Angular-Version des Remotes jetzt nicht mehr?
