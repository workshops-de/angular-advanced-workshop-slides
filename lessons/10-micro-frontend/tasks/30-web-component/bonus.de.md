- **Das Element vom Host aus konfigurieren** Die Bewertung hat mehr Inputs als `value`. Lass den Host `max` auf `10` setzen und die Bewertung auf `readonly` umschalten, nachdem der Benutzer einmal geklickt hat. Welches von beiden ist eine Property, welches könnte ein Attribut sein, und was bedeutet das für `[max]{:html}` im Vergleich zu `max="10"{:html}`?

---

- **Die Styles isolieren** Die Sterne bringen ihr eigenes CSS mit. Setze `encapsulation: ViewEncapsulation.ShadowDom{:ts}` an der `Rating{:ts}`-Komponente und vergleiche, wie sich ein globales `button { color: red; }` des Hosts vorher und nachher auf die Sterne auswirkt.

---

- **Über Versionen nachdenken** Der Remote liefert jetzt sein eigenes Angular mit. Was müsstest du ändern, um den Remote mit einer anderen Angular-Version als der Host zu bauen? Was bleibt ein gemeinsamer Vertrag zwischen beiden Teams (Tag-Name, Properties, Events), und wo würdest du ihn dokumentieren?
