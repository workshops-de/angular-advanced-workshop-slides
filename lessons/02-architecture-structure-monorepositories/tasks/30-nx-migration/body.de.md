Wandle den Angular-CLI-Workspace in ein Nx Mono-Repo um und verschiebe beide Apps in den Standardordner `apps/`. Die Nx-Pakete sind bereits installiert, du führst also nur Befehle aus.

- **Nx initialisieren** Führe `nx init{:bash}` im Projektverzeichnis aus. Markiere `build{:bash}` und `test{:bash}` als cachebar und überspringe das Setup für Nx Cloud und KI-Agenten. Es gibt noch kein `lint{:bash}`-Target, daher bietet Nx es nicht an. Linting folgt in einer späteren Aufgabe.

---

- **Ergebnis lesen** Öffne `nx.json`, die neuen `project.json`-Dateien und die `scripts` in der `package.json`. Finde heraus, was `angular.json` ersetzt hat, wo der Cache aktiviert wird und welche Befehle jetzt über `nx{:bash}` laufen.

---

- **Apps verschieben** Die Apps liegen noch in `projects/`. Verschiebe `bookmonkey-client` und `rating` mit dem Nx-Generator `move{:bash}` nach `apps/`, ein Projekt nach dem anderen.

---

- **Übrige Pfade korrigieren** Der Generator aktualisiert nicht jede Referenz. Führe `nx build bookmonkey-client{:bash}` aus und behebe, was nicht mehr funktioniert:
  - den Pfad-Alias `@workshop-support` in der `tsconfig.json`
  - den Dateipfad in `apps/rating/federation.config.mjs`. Was diese Datei macht, ist Thema der späteren Lektion zu Micro Frontends. Ersetze vorerst nur `projects/` durch `apps/`.
  - die Suche nach `tsconfig.spec.json` für das Vitest-Setup in `vite.config.mts`

---

- **Graph und Cache prüfen** Führe `nx graph{:bash}` aus und sieh dir beide Apps an. Führe dann `nx run-many -t build{:bash}` zweimal aus. Beim zweiten Lauf müssen beide Builds aus dem Cache kommen.
