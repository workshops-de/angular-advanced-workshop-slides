Die Libraries existieren, aber nichts hindert ein Feature daran, ein anderes Feature zu importieren. Erzwinge die Architektur mit Tags und einer Lint-Regel, sodass ein Verstoß `nx lint{:bash}` fehlschlagen lässt. Das ADR hat diese Regeln bereits angekündigt.

- **Linting einrichten** Öffne `tools/tasks/setup-lint.mjs` und lies, was das Script macht. Führe dann `npm run task:setup-lint{:bash}` aus. Danach muss `nx lint bookmonkey-client{:bash}` erfolgreich durchlaufen.

---

- **Tags planen** Jedes Projekt erhält zwei Tags: ein `type:{:text}` für die Schicht und ein `scope:{:text}` für den fachlichen Bereich. Die Libraries haben ihr `type:{:text}`-Tag bereits. Entscheide, welche Libraries `scope:shared{:text}` sind und welche zu `books` oder `dashboard` gehören. Halte die erlaubten Abhängigkeiten als Tabelle fest, eine Zeile pro Tag.

---

- **Scope-Tags ergänzen** Ergänze die fehlenden `scope:{:text}`-Tags in der `project.json` der fünf Libraries.

---

- **Regeln schreiben** Konfiguriere `@nx/enforce-module-boundaries{:text}` in der `eslint.config.mjs` mit einem `depConstraints{:ts}`-Eintrag pro Tag aus deiner Tabelle. Abhängigkeiten zeigen nur nach unten: Ein Feature importiert nie ein anderes Feature, und ein Scope nutzt nur seinen eigenen Code und `shared{:text}`.

---

- **Absichtlich eine Regel verletzen** Importiere `@bookmonkey/feature-dashboard` in einer Datei von `feature-books` und führe `nx lint feature-books{:bash}` aus. Lies die Meldung und entferne den Import wieder. Mache dasselbe mit einer `ui`-Library, die ein `feature` importiert.

---

- **Regeln dokumentieren** Ersetze den Hinweis auf spätere Regeln in `docs/adr/0001-feature-structure.md` durch einen Abschnitt _Module boundaries_, der deine Tag-Tabelle und die erlaubten Abhängigkeiten enthält. Führe dann `nx run-many -t lint build test{:bash}` aus und **committe** deine Arbeit.
