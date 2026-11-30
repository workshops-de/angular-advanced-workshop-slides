Code-Strukturen erodieren unbemerkt. **Architekturtests** verwandeln die Regeln deiner Architektur in Tests, die fehlschlagen, wenn jemand sie bricht. Du verwendest [ArchUnitTS](https://github.com/LukasNiessen/ArchUnitTS) (Paket `archunit`, bereits installiert).

ArchUnitTS liest deine Quelldateien über das Dateisystem. Dafür braucht es Node, alle anderen Projekte laufen hier aber im Browser. Deshalb liegen die Tests in einer eigenen Library.

---

- **Library erstellen** Führe `npm run task:create-architecture-lib{:bash}` aus. Das Script generiert `libs/architecture-tests` mit dem Nx-Library-Generator und richtet sie so ein, dass sie in Node läuft. Wirf einen Blick in `tools/tasks/create-architecture-lib.mjs` und `libs/architecture-tests/vite.config.mts`, um zu sehen, was es getan hat.

---

- **Zwei Tests schreiben** in `libs/architecture-tests/src/architecture.spec.ts` mit `projectFiles(...){:ts}` aus `archunit`:
  - In `libs/**` gibt es **keine zirkulären Abhängigkeiten**.
  - Dateien in `feature-books` **hängen nicht von** Dateien in `feature-dashboard` **ab**.

Führe `npx nx test architecture-tests{:bash}` aus.

---

- **Beheben, was der Test findet** Der erste Test ist rot. Er hat einen echten Zyklus in `libs/core` gefunden. Lies die Fehlermeldung, durchbrich den Zyklus und führe den Test erneut aus, bis er grün ist.

---

- **Beweisen, dass der zweite Test funktioniert** Importiere vorübergehend etwas aus `feature-dashboard` in einer Datei von `feature-books`. Der Test muss rot werden. Entferne den Import anschließend wieder.

---

- **Den Test cachen** `nx test architecture-tests{:bash}` wird gecacht, aber Nx weiß nicht, dass der Test die Quellen **aller** Libraries liest. Führe ihn zweimal aus und beobachte den Cache-Treffer. Ändere dann eine Datei in `feature-books` und führe ihn erneut aus: Der Cache darf nicht verwendet werden. Erweitere dazu `targets.test.inputs{:json}` in der `project.json` der Library.

> Die zweite Regel überschneidet sich mit den Nx Module Boundaries aus der Lektion zur Architektur. Architekturtests sind flexibler: Du kannst deine **eigenen** Schichten testen, ohne an Tags und Vertical Slices gebunden zu sein.
