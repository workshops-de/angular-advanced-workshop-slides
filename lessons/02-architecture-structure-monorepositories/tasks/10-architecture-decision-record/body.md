Write down the architecture decision of this lesson in an ADR, before you change any code. The decision: structure the code by feature instead of by layer.

- **Create the ADR file** Add `docs/adr/0001-feature-structure.md`. The number keeps decisions in order, the name says what was decided.

---

- **Describe the context** Add a title and the header with `Status` and `Last Update`. Then explain the problem: the app grows, a second app exists and several teams work in the same code. List what you need from the structure.

---

- **Compare the options** Compare at least two options for the code structure in a table with a short description and the downsides, for example layers and feature slices.

---

- **Make the decision** Write down what you decide. Keep it short, one or two sentences.

---

- **List the consequences** Name what gets better and which trade-offs you accept. Add a note that the rules for module boundaries follow later.
