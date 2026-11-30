Jetzt testest du den **Kernpfad** der App so, wie ein Benutzer ihn durchläuft: ein Buch finden und seine Detailseite öffnen. Alles ist echt: Browser, App, Backend. Halte die Anzahl der E2E-Tests klein. Sie sind langsam und prüfen viel auf einmal.

Stelle sicher, dass das Backend läuft (`npx bookmonkey-api{:bash}`).

---

- **Spec-Datei anlegen** `apps/bookmonkey-client-e2e/src/books.spec.ts`. Lass `example.spec.ts` unverändert.

---

- **Den Kernpfad schreiben** in einem Test `search for a book and open its detail page{:ts}`:
  - Öffne die App und klicke auf den Sidebar-Link _Books_. Prüfe, dass die URL auf `/books` endet.
  - Gib _Hobbit_ in das Suchfeld ein (Rolle `searchbox{:ts}`).
  - Erwarte, dass eine Überschrift der Ebene 3, die zu _Hobbit_ passt, sichtbar ist.
  - Klicke auf den ersten Link _More_.
  - Erwarte, dass die URL zu einer Detail-URL passt (`/books/detail/` gefolgt von Ziffern) und dass eine Überschrift der Ebene 1 zu _Hobbit_ passt.

Führe `npx nx e2e bookmonkey-client-e2e{:bash}` aus.

> Das Backend liefert nur einen Teil der Bücher. _Hobbit_ gehört dazu. Eine Suche nach einem Buch außerhalb davon würde nichts finden.
