Die API-Adresse ist eine Konstante im `BooksClient`. Dadurch braucht jede Stage einen eigenen Build. Verschiebe sie in eine JSON-Datei, die die Pipeline nach dem Build ersetzen kann, sodass ein Artefakt überall läuft.

- **Konfigurationsdatei anlegen** Die Datei gehört zum `books`-Slice und muss unverändert in der Build-Ausgabe landen. Lege `config/books.json` im Ordner `public` von `bookmonkey-client` an. Sie enthält den Schlüssel `apiUrl{:json}` mit der aktuellen Adresse.

---

- **Im Slice einlesen** Erstelle in `feature-books` einen Service `BooksConfig`. Er lädt die Datei mit `httpResource(){:ts}`. Beschreibe den Inhalt mit einem Valibot-Schema, das für `apiUrl{:ts}` nur eine gültige URL akzeptiert. Eine fehlerhafte Datei darf nicht in den restlichen Code gelangen.

---

- **Im Client verwenden** Entferne die Konstante aus dem `BooksClient`. Lies die Adresse mit `value(){:ts}` der Config-Resource. Solange die Datei nicht geladen ist, muss die Anfrage einer Resource im Leerlauf (_idle_) bleiben: Gib dafür `undefined{:ts}` aus ihrer Request-Funktion zurück.

---

- **Test reparieren** `books-client.spec.ts` benötigt jetzt eine Konfiguration. Stelle einen Stub für `BooksConfig` bereit und führe `nx test feature-books{:bash}` aus.

---

- **Adresse ohne Build ändern** Starte die App mit `nx serve bookmonkey-client{:bash}` und öffne den Tab _Network_. Ändere `apiUrl{:json}` in der JSON-Datei und lade neu. Die Anfragen gehen an die neue Adresse. Trage dann einen Wert ein, der keine URL ist, und finde heraus, was passiert.

---

- **Entscheidung festhalten** Lege `docs/adr/0002-runtime-configuration.md` an: `environment`-Dateien zur Build-Zeit, eine globale JSON oder eine JSON pro Slice? Führe dann `nx run-many -t lint build test{:bash}` aus und **committe** deine Arbeit.

---

- **Über die Registrierung nachdenken** Warum stellt die App die Konfiguration nicht in `app.config.ts` bereit? Führe nach einem Versuch `nx lint bookmonkey-client{:bash}` aus und lies die Meldung.
