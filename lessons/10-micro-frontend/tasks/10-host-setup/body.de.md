Der Workspace enthält eine zweite Anwendung: `apps/rating`. Sie ist ein kleiner **Remote**, der eine 5-Sterne-Bewertung anbietet und bereits für **Native Federation** vorbereitet ist. Der BookMonkey-Client wird zum **Host**. In dieser Aufgabe richtest du nur den Host ein. In der nächsten lädst du die Bewertung in ihn.

---

- **Den Remote ansehen** Starte ihn mit `npx nx serve rating{:bash}` und öffne ihn im Browser:
  - Öffne `http://localhost:4201` und klicke auf die Sterne.
  - Lies `apps/rating/federation.config.mjs`. Welchen `name` hat der Remote und was stellt er per `exposes{:ts}` bereit?
  - Öffne `http://localhost:4201/remoteEntry.json`. Diese Datei beschreibt den Remote zur Laufzeit.

---

- **Den Host initialisieren** Lass den Native-Federation-Generator den `bookmonkey-client` als `dynamic-host{:bash}` vorbereiten. Host und Remote werden zur Laufzeit über ein Manifest verbunden, zum Hinzufügen eines Remotes ist kein neuer Build nötig.
  - Führe den `init`-Generator von `@angular-architects/native-federation` aus.
  - Lies, was sich geändert hat: `main.ts`, die neue `bootstrap.ts`, `federation.config.mjs`, `public/federation.manifest.json` und `project.json`.
  - Warum ruft `main.ts` nur `initFederation(){:ts}` auf und lädt die Anwendung erst danach?

---

- **Den Remote registrieren** Trage die Bewertung in `public/federation.manifest.json` ein. Der Schlüssel muss der `name` des Remotes sein, der Wert die URL seiner `remoteEntry.json`.

---

- **Den Loader injizierbar machen** Das `loadRemoteModule(){:ts}` auf oberster Ebene ist veraltet (deprecated). `initFederation(){:ts}` gibt ein eigenes `loadRemoteModule(){:ts}` zurück, das du per Dependency Injection weiterreichst.
  - Erstelle in `libs/core` einen `InjectionToken{:ts}` namens `REMOTE_MODULE_LOADER{:ts}` und exportiere ihn.
  - Lass `bootstrap.ts` eine Funktion `bootstrap(){:ts}` exportieren, die den Loader entgegennimmt und unter diesem Token bereitstellt.
  - Lass `main.ts` den von `initFederation(){:ts}` zurückgegebenen Loader übergeben.

---

- **Den Host zum Laufen bringen** Starte den Host mit `npx nx serve bookmonkey-client{:bash}`. Zwei Dinge gehen schief, beide sind typisch, wenn man Abhängigkeiten zur Laufzeit teilt:
  - Der Build schlägt mit Fehlern wie _Could not resolve "node:fs"_ fehl. `@angular/cdk` liefert einen Einstiegspunkt für Schematics mit, der nur in Node.js läuft. Halte ihn aus dem Browser-Bundle heraus.
  - Die Seite bleibt weiß und die Konsole meldet _Unable to resolve specifier '@angular/common/locales/de'_. Der Host registriert deutsche Locale-Daten, diese Datei muss also Teil der Import Map sein.

Der BookMonkey-Client muss genauso aussehen und sich genauso verhalten wie vorher. Prüfe `http://localhost:4200/federation.manifest.json` im Network-Tab.
