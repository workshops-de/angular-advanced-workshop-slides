- **Create the ADR file** Use this skeleton for the file.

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

- **Describe the context** Good context points are facts, not wishes:
  - Code that changes together should live together.
  - Dependencies between parts must be visible and enforceable.
  - Several teams work in parallel without blocking each other.
  - A second app can reuse code without copying it.

---

- **Compare the options** Use one table.

```md
| Option             | Description                          | Downsides                                  |
| ------------------ | ------------------------------------ | ------------------------------------------ |
| **Layers**         | Folders by technical type            | One feature is spread over many folders    |
| **Feature slices** | Folders by use case, shared in data/ | Slices must not import each other          |
```

---

- **Make the decision** One or two sentences are enough.

```md
**Feature slices.** Code is structured by feature, not by layer. Slices only share code through a common `shared` part.
```

---

- **List the consequences** Include good and bad effects, for example locality of changes, clear ownership per feature and the effort of keeping slices from importing each other. Add that rules for module boundaries follow later.
