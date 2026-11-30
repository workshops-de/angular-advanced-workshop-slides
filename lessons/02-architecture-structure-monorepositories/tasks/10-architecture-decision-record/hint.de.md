- **ADR-Datei anlegen** Verwende dieses Grundgerüst für die Datei.

```md
<!-- docs/adr/0001-feature-structure.md -->
# ADR 0001: Feature-Based Structure

**Status:** Accepted
**Last Update:** 2026/11/22

## Context

## Considered Options

## Decision

## Consequences
```

---

- **Kontext beschreiben** Gute Punkte für den Kontext sind Fakten, keine Wünsche:
  - Code, der sich gemeinsam ändert, sollte auch gemeinsam liegen.
  - Abhängigkeiten zwischen Teilen müssen sichtbar und durchsetzbar sein.
  - Mehrere Teams arbeiten parallel, ohne sich gegenseitig zu blockieren.
  - Eine zweite App kann Code wiederverwenden, ohne ihn zu kopieren.

---

- **Optionen vergleichen** Verwende eine einzige Tabelle.

```md
| Option             | Description                          | Downsides                                  |
| ------------------ | ------------------------------------ | ------------------------------------------ |
| **Layers**         | Folders by technical type            | One feature is spread over many folders    |
| **Feature slices** | Folders by use case, shared in data/ | Slices must not import each other          |
```

---

- **Entscheidung treffen** Ein bis zwei Sätze genügen.

```md
**Feature slices.** Code is structured by feature, not by layer. Slices only share code through a common `shared` part.
```

---

- **Konsequenzen auflisten** Nenne positive und negative Auswirkungen, zum Beispiel die Lokalität von Änderungen, klare Verantwortlichkeiten pro Feature und den Aufwand, Slices davon abzuhalten, sich gegenseitig zu importieren. Ergänze, dass die Regeln für Module Boundaries später folgen.
