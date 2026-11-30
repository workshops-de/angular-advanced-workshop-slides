Teile den Code von `bookmonkey-client` in Libraries auf. Zwei npm-Scripts übernehmen die repetitive Arbeit. Du entscheidest über den Zuschnitt, führst die Scripts aus und prüfst das Ergebnis.

- **Zuschnitt planen** Ordne den Code fünf Libraries zu. Nutze dafür die Ordner `workshop-support/` und `books/`:
  - `core` für den `Notifier` und seinen `NotificationHost`
  - `ui` für die `Sidebar`
  - `util` für die reinen Funktionen `bookMatches{:ts}` und `classifyMarkSegments{:ts}`
  - `feature-dashboard` für die `Welcome`-Seite
  - `feature-books` für alles innerhalb von `books/`

---

- **Libraries generieren** Öffne `tools/tasks/generate-libs.mjs` und finde den Aufruf `nx g @nx/angular:library{:bash}`. Prüfe, ob dein Plan zur Liste der Libraries passt. Führe dann `npm run task:generate-libs{:bash}` aus.

---

- **Generator-Ausgabe prüfen** Sieh dir die Änderungen in Git an. Finde heraus, was mit `tsconfig.json`, `tsconfig.base.json` und `nx.json` passiert ist und woraus eine generierte Library besteht. **Committe** anschließend die generierten Libraries. Das nächste Script verschiebt viele Dateien. Ein Commit ist dein Sicherheitsnetz: Wenn etwas schiefgeht, bist du nur einen Befehl von einem funktionierenden Stand entfernt.

---

- **Code verschieben** Öffne `tools/tasks/move-to-libs.mjs`, lies, was wohin verschoben wird, und führe `npm run task:move-to-libs{:bash}` aus. Danach ist der Ordner `workshop-support/` verschwunden und der alte Alias `@workshop-support` entfernt.

  **Tipp (Windows und Linux):** Wenn das Verschieben der Dateien fehlschlägt, hält deine IDE vermutlich eine Dateisperre darauf. Das ist uns bei JetBrains-IDEs (z. B. WebStorm, IntelliJ IDEA) aufgefallen. Schließe die IDE, führe das Script erneut aus und öffne die IDE danach wieder.

---

- **Prüfen und committen** Das Script hat viel geändert. Nimm dir Zeit und prüfe jede Änderung, bevor du committest. Achte darauf, dass Dateien verschoben und nicht neu geschrieben wurden und dass sich in den Apps nur Imports geändert haben. **Committe** das Verschieben anschließend als eigenen Commit. Kleine Commits mit klarer Nachricht sind die Arbeitsweise in einem echten Team. Außerdem kannst du so einen Schritt rückgängig machen, ohne den anderen zu verlieren.

---

- **Public API prüfen** Öffne die `src/public-api.ts` jeder Library. Finde heraus, warum `NotificationHost` nicht exportiert wird.

---

- **Ergebnis prüfen** Führe `nx run-many -t build test{:bash}` aus. Öffne `nx graph{:bash}` und prüfe, dass `feature-books` nur von `util` abhängt.
