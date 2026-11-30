Events sind nicht an einen einzelnen Store gebunden: Jeder Store, der im Scope liegt, kann darauf reagieren. Nutze das, um den `BookStore{:ts}` mit den Ergebnissen der Suche aus der vorherigen Aufgabe aktuell zu halten.

- **Im `BookStore` lauschen** Erweitere `withBooks(){:ts}` um einen `withReducer{:ts}`, der `bookSearchEvents.searchSucceeded{:ts}` behandelt. Ein Reducer darf einen Entity-Updater zurückgeben, du brauchst also kein `patchState{:ts}`.

---

- **Gefundene Bücher per Upsert übernehmen** Gib im Reducer `upsertEntities(books, bookConfig){:ts}` zurück. Bereits bekannte Bücher werden aktualisiert, neue hinzugefügt.

---

- **Ergebnis prüfen** Suche nach einem Buch, das nicht unter den ersten 15 Ergebnissen der Liste vorkommt, und öffne dann die Books-Seite. Das Buch muss dort ohne weitere Anfrage erscheinen.
