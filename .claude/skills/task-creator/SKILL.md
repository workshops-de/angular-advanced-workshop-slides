---
name: task-creator
description: Writes & checks workshop lessons (English and German) based on given templates
---

# SKILL.md

A lesson consists of a `body.md`, `hint.md` and an optional `bonus.md`.
Each of these files is also provided in German (`body.de.md`, `hint.de.md`, `bonus.de.md`).

## Structure of a lesson

```
lessons/
- 01-my-lesson/
   - task.yml
   - body.md
   - body.de.md # German version
   - hint.md
   - hint.de.md # German version
   - bonus.md # optional
   - bonus.de.md # optional - German version
   - assets/ # optional - images linked in md-files of the task
```

## Task metadata

- A task has a `task.yml` file with technical details to include the task in the eClassroom
- Use [task.template.yml](./references/task.template.yml) if you need to write/update one.
- A solution-Commit has the structure: solution--<topic>-<topic-part>
  - derive the title of a task from <topic-parts>

## Languages

Tasks are available in English and German.

- English is the default: `body.md`, `hint.md`, `bonus.md`.
- German files carry the suffix `.de` **before** the file extension: `body.de.md`, `hint.de.md`, `bonus.de.md`.
- Templates in `./references` follow the same convention. Currently available:

  | File                                                               | Language |
  | ------------------------------------------------------------------ | -------- |
  | [body.template.md](./references/body.template.md)                  | English  |
  | [body.de.template.md](./references/body.de.template.md)            | German   |
  | [hint.template.md](./references/hint.template.md)                  | English  |
  | [hint.de.template.md](./references/hint.de.template.md)            | German   |

  Bonus files use the body templates.

- When writing or updating a task, keep both language versions in sync (same steps, same order, same separators). If only one language is requested, mention that the other one needs an update.
- German text: professional, friendly tone. Address attendees consistently (same form of address across the lesson).
- Source code stays untouched in the German version: code blocks, inline code, identifiers and the file name comments in code blocks (e.g. `// <file-name.ts of the affected module>`) are **not** translated. Only the surrounding prose is.
- The Markdown rules below (renderer, inline code highlighting) apply to both languages.

## Write understandable tasks

- The task description shall guide the attendee to solve a task alone.
- Although we want to provide all details needed to solve a task we do not overwhelm the attendee with a wall of text. Include what is really needed.
- Follow the [body template](./references/body.template.md) (German: [body.de.template.md](./references/body.de.template.md)) to learn about the structure
  - Each task is separated by `---` to make the overall text more readable

## Markdown renderer

eClassroom renders `body.md`, `hint.md` and `bonus.md` (and their `.de` counterparts) with [Earmark](https://earmark.hexdocs.pm/readme.html), the Elixir Markdown parser. Earmark treats a matched pair of block-level HTML tags (e.g. `<details>...</details>`) as a single **verbatim** AST node - it does not parse Markdown (code fences, inline code, bold, ...) nested inside raw HTML.

- Do not use `<details>`/`<summary>` (or any other raw-HTML wrapping) in any of these files - Markdown/Shiki-highlighted content inside them renders as flat, unstyled text in eClassroom, confirmed live.
- If a user explicitly asks for a `<details>`/`<summary>` collapsible section, tell them that formatted Markdown text (code blocks, inline code, etc.) inside a `<summary>`/`<details>` block is not rendered by eClassroom's Earmark-based parser, and that it should not be used for that reason.

## Inline code highlighting

The eClassroom Markdown parser highlights code with [Shiki](https://shiki.style/packages/rehype#inline-code) (`inline: 'tailing-curly-colon'`).
Inline code is highlighted by appending a `{:<lang>}` marker **inside** the backticks, directly after the code:

| Write this                     | Instead of this           | Language |
| ------------------------------ | ------------------------- | -------- |
| `` `input(){:ts}` ``           | `` `input()` ``           | `ts`     |
| `` `[content]{:html}` ``       | `` `[content]` ``         | `html`   |
| `` `<input>{:html}` ``         | `_<input>_`               | `html`   |
| `` `count = signal(0){:ts}` `` | `` `count = signal(0)` `` | `ts`     |

Rules:

- Applies to `body`, `hint` and `bonus` files in every language.
- The marker sits inside the backticks: `` `code{:ts}` `` ✅, `` `code`{:ts} `` ❌.
- Always use a marker for code (TypeScript → `ts`, templates → `html`, styles → `css`, shell → `bash`); a code span without marker stays unhighlighted.
- Use it for code snippets, identifiers, bindings and API calls. Plain terms, file names and paths (`src/app/app.ts`) and UI labels stay without a marker or in _italics_ as before.
- When updating an existing lesson, add the marker to the inline code you touch; do not rewrite untouched lessons.
- Never put JS template strings (backticks, `${...}`) into inline code; the backticks break the inline Shiki marker. Describe the value in prose or _italics_ instead (e.g. _/books/:isbn_) and show the full snippet in a fenced block in the hint file.
- Code blocks keep using fenced blocks with a language (` ```ts `, ` ```html `) as shown in the [hint template](./references/hint.template.md) (German: [hint.de.template.md](./references/hint.de.template.md)).

## Provide valuable hints

- Hints...
  - contain technical details on how the task has to be solved.
  - Attendees are considered to learn a complete new area.
  - are an important pillar to provide code snippets, to help with syntax and understanding
  - should follow the order of task steps defined in the corresponding body file.
  - are a safe harbour for an attendee. Easy to follow, no tricks. Straight forward code hints to get the solution work.

## Bonus

- If you write a new task, ask if you should add a bonus.
- Bonus descriptions are for fast and more experienced attendees.
- Recommend a bonus task that fits the respective topic
- Bonus tasks also follow the body template ([English](./references/body.template.md), [German](./references/body.de.template.md))
