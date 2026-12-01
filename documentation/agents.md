# OpenWord agent reference

Concise reference for agents driving the `open-word` CLI or `@wae/open-word` SDK. Documents are authoritative; commands and flags below are taken from `src/cli.ts`, types from `src/types.ts`.

- **GUI** (`open-word gui`): humans write, review pagination and adjust layout. The CLI `open` command is not a GUI entry — it prints a document summary and exits.
- **SDK**: template filling, anchor-based edits, replacement rules, inspection, DOCX/PDF export and native-project save.
- **Not delivered yet**: rendered page counts, page-number APIs, SVG/PNG/PDF renderers, and `dotx`/`dotm`/`doc`/`odt` import or export.

## Discover capabilities first

Always start with the capability preflight:

```bash
open-word capabilities --json
```

`--json` is a global flag registered by `@wae/commander`; `emitResult` writes one machine envelope:

```json
{ "schema": "wae.cli-result/v0", "ok": true, "data": { "engine": {}, "project": "supported", "formats": {}, "checks": {}, "renderers": {}, "exportTargets": {} } }
```

A failure uses `{ "schema": "wae.cli-result/v0", "ok": false, "error": { "code": "...", "message": "..." } }`. For the current build the matrix is:

| Area | Supported | Partial | Unsupported |
| --- | --- | --- | --- |
| Import | `docx`, `docm`, `md`, `html`, `txt` | `rtf`, `pdf` | `dotx`, `dotm`, `doc`, `odt` |
| Edit | `docx`, `docm`, `md`, `html`, `txt`, `rtf` | `pdf` | `dotx`, `dotm`, `doc`, `odt` |
| Export | `docx`, `md`, `html`, `pdf`, `txt` | `docm`, `rtf` | `dotx`, `dotm`, `doc`, `odt` |
| Checks | `sections`, `tables`, `links`, `images`, `styles`, `fonts` | — | — |
| Renderers | — | — | `svg`, `png`, `pdf` |
| Export targets | `docx`, `pdf`, `html`, `md`, `txt` | `rtf` | `dotx` |

`project` is `supported`, and `engine.package` is `open-word-document`. Re-read the live matrix instead of hard-coding these values; a method or extension is never a capability by itself.

## CLI entry points

Binary: `open-word` (`dist/cli.js`). Global flags: `--json` (machine envelope) and `--no-interactive` are hidden framework globals; `--locale <id>` is registered by the locales loader.

| Command | Positionals | Key options |
| --- | --- | --- |
| `capabilities` | — | — |
| `create` | — | `--out <file>` (required), `--title`, `--template`, `--overwrite` |
| `open` | `<file>` | — |
| `save` | `<file>` | `--out <file>` (required), `--overwrite` |
| `inspect` | `<file>` | `--checks styles,fonts,images,sections,tables,links` |
| `find` | `<file> <query>` | `--limit <count>` |
| `stats` | `<file>` | — |
| `outline` | `<file>` | — |
| `edit` | `<file>` | Compatibility only: prefer `word.edit([...])` from TypeScript. Options: `--paragraph`, `--heading` + `--level`, `--heading-id <section-N>` + `--level`, repeatable `--bullet`, repeatable `--numbered` + `--numbered-start`, `--quote`, `--code` + `--code-lang`, `--table <json>`, `--duplicate-block <id>`, `--title`, `--author`, `--expected-revision`, `--out`, `--overwrite` |
| `replace` | `<file>` | `--find`, `--with`, `--ignore-case`, `--whole-word`, `--out`, `--overwrite` |
| `template` | `<file>` | Compatibility only: `edit([{ type: 'template.fill', values }])` is the recommended form. `--values <json>` (required), `--out <file>` (required), `--overwrite` |
| `undo` / `redo` | `<file>` | `--steps <count>` |
| `merge` | `<file> <other>` | — |
| `export` | `<file>` | `--format docx\|dotx\|pdf\|html\|md\|txt\|rtf`, `--out <file>`, `--overwrite` |
| `gui` | — | — |

Exit codes: `0` success, `1` a failed inspection (`passed: false`) or an action failure, `2` argument/validation failure. `undo`, `redo` and `merge` write back only when the input is `.oword`; other formats stay in memory because a one-shot CLI process has an empty history.

## Recommended workflows

Start a user-facing session with one command:

```bash
open-word create --out draft.docx --title "Account review" --overwrite
open-word open draft.docx    # prints the document summary; it opens no window
open-word gui                # the only GUI entry
```

Humans use the GUI (`open-word gui`) for layout and pagination review; `open-word open <file>` stays a read-only CLI summary. Agents fill templates, apply replacement rules and export through a TypeScript script; the CLI `edit` and `template` commands stay for compatibility but are no longer the recommended entry.

```ts
import { OpenWord } from '@wae/open-word';

const word = new OpenWord();
await word.open({ path: 'offer-template.docx' });

// Fill business data, then normalise wording and check the delivered format.
await word.edit([
    { type: 'template.fill', values: { customer: 'ACME', amount: '1,200.00', due: '2026-12-01' } },
    { type: 'paragraph.append', text: 'Payment is due within 30 days.' },
]);
await word.replace('DRAFT', 'FINAL', { wholeWord: true });

const docx = await word.export({ format: 'docx', target: 'offer.docx', overwrite: true });
const pdf = await word.export({ format: 'pdf', target: 'offer-review.pdf', overwrite: true });
await word.save('offer.oword', { overwrite: true });
await word.dispose();

// Reopen the native project and inspect the exported DOCX for delivery.
const reopened = new OpenWord();
await reopened.open({ path: 'offer.oword' });
const review = await reopened.inspect({ path: 'offer.docx' }, { checks: ['sections', 'tables', 'fonts'] });
console.log(docx.revision, pdf.revision, review.passed, review.issues);
await reopened.dispose();
```

Paginate the exported PDF rather than predicting page breaks from the document model; the engine has no page-count API. `inspect` accepts only the checks listed in the capability matrix.

The workflow above ships as a runnable example with content assertions:

```bash
pnpm --filter @wae/open-word run build:test
node projects/packages/open-word/dist-test/examples/offer-workflow.js
```

`projects/packages/open-word/examples/offer-workflow.ts` generates its own template fixture, delivers DOCX, review PDF and native project, then reopens every artifact and asserts placeholder replacement, the table grid, list items and the PDF page objects. CI runs it against a staged binding (`OPEN_WORD_NATIVE`), so the documented chain is executed, not just described.

## Edit-operation JSON

`edit` takes a non-empty array. Parsing, validation and graph-dependent checks run against a staging copy before the committed document changes; each applied operation advances the revision once. Pass `expectedRevision` to reject a stale batch.

```json
{
  "expectedRevision": 4,
  "operations": [
    { "type": "heading.append", "level": 1, "text": "Summary" },
    { "type": "paragraph.append", "text": "Numbers held." },
    { "type": "block.duplicate", "id": "section-2" }
  ]
}
```

| Type | Fields |
| --- | --- |
| `paragraph.append` | `text` |
| `heading.append` | `level` 1–6, `text` |
| `heading.insert` | `index` (zero-based flat block index), `level` (1–6), `text`; inserts before the addressed block, joining its container when the target is nested |
| `heading.setLevel` | `id` (`section-N`), `level` 1–6; changes only the level, keeping the title and children |
| `heading.setText` | `id` (`section-N`), `text`; replaces only the title, keeping the level, children and position |
| `list.append` | `items: string[]`, `ordered?`, `start?` (ordered only) |
| `list.setOrdered` | `id` (`node-N`), `ordered`; switches between bullets and numbers, keeping items and nesting |
| `list.setStart` | `id` (`node-N`), `start` (positive integer); renumbers an ordered list from `start`, bullets are refused |
| `list.setItem` | `id` (`node-N`), `item` (zero-based), `text` (non-blank); replaces one item's text, keeping its number, nesting and check state |
| `list.setItemChecked` | `id` (`node-N`), `item` (zero-based), `checked`; sets a task item's check state, refuses a bullet or numbered list |
| `list.setItemTask` | `id` (`node-N`), `item` (zero-based), `task`, `checked?`; makes an item a task (default unchecked) or clears the task marker, keeping its text and children |
| `list.moveItem` | `id` (`node-N`), `item` (zero-based), `index` (zero-based target position inside the list); moves an item with its text, check state and children, renumbering an ordered list from its first number |
| `list.moveItemTo` | `id` (source list), `item` (zero-based), `target` (destination list), `index` (zero-based insertion point, up to the destination item count); moves an item with its nested children between lists, renumbers each ordered run, and refuses a destination nested inside the moved item |
| `list.sortItems` | `id` (`node-N`), optional `ascending` (default `true`); sorts the list's top-level items by their text, moving each item's check state and nested children with it, comparing numbers numerically and other keys case-insensitively with blank items trailing in both directions, and renumbering an ordered run from its first number |
| `list.reverseItems` | `id` (`node-N`); flips the list's top-level items, moving each item's check state and nested children with it, and renumbering an ordered run from its first number |
| `list.indentItem` | `id` (`node-N`), `item` (zero-based, at least `1`); nests the item under the item before it as a child list, joining an existing nested run of the same marker style and renumbering ordered runs on both levels; the first item is refused |
| `list.unindentItem` | `id` (`node-N`), `item` (zero-based); lifts the item's nested list back into the parent run directly after it and sweeps the empty nested block, renumbering an ordered run; an item without a nested list of the same marker style is refused |
| `list.insertItem` | `id` (`node-N`), `item` (zero-based, up to the item count), `text` (non-blank); inserts a plain item, renumbering an ordered list from the number its first item carried |
| `list.duplicateItem` | `id` (`node-N`), `item` (zero-based); deep-copies the item directly after the source, keeping its text, task marker, check state and nested children, renumbering an ordered list from its first number |
| `list.removeItem` | `id` (`node-N`), `item` (zero-based); removes the item and everything nested under it, renumbers an ordered list, refuses to empty the list |
| `taskList.append` | `items: (string \| { text, checked? })[]`; exports keep `[ ]`/`[x]` |
| `quote.append` | `text` (non-empty) |
| `quote.setText` | `id` (`node-N`), `text` (non-empty); replaces the quote's content with one paragraph, keeping its id and position |
| `code.append` | `text` (non-empty), `language?` |
| `code.setLanguage` | `id` (`node-N`), `language?`; changes only the tag, an omitted or empty tag clears it |
| `code.setText` | `id` (`node-N`), `text` (non-empty); replaces only the source text, keeping the tag and position |
| `table.append` | `rows: string[][]` (at least one row and cell) |
| `table.setCaption` | `table`, `caption?`; omit or `null` clears, a present caption is trimmed and must not be blank |
| `table.sortRows` | `table`, `column` (zero-based cell index), optional `ascending` (default `true`); sorts only the body band, comparing numeric keys numerically and other keys case-insensitively, with blank keys always trailing; refuses body rows that contain `rowspan > 1` |
| `table.transpose` | `table`; flips the grid so every row becomes a column; head and footer rows fold into the body and the report's `headRows`/`footRows` disclose that loss; refuses tables that are not rectangular or contain spanning cells |
| `table.setHeader` | `table` (zero-based), `cells: string[]`; replaces the header row, an empty array removes it |
| `table.setFooter` | `table` (zero-based), `cells: string[]`; replaces the footer row, an empty array removes it |
| `table.setHeaderRows` | `table` (zero-based), `rows: string[][]`; replaces the whole header band, every row must have the same cell count, an empty array removes it |
| `table.setFooterRows` | `table` (zero-based), `rows: string[][]`; replaces the whole footer band, every row must have the same cell count, an empty array removes it |
| `metadata.set` | at least one of `title`, `author`, `language` (non-empty tag), `tags: string[]`; an empty `tags` array clears them |
| `document.replaceText` | `find` (non-empty), `replace`, `caseSensitive?`, `wholeWord?`, `regex?`, `limit?` |
| `block.remove` | `id` (`section-N` or `node-N`) |
| `paragraph.insert` | `index`, `text` |
| `paragraph.update` | `id` or `index`, `text` (target must be a paragraph) |
| `block.move` | `id`, `index` |
| `block.duplicate` | `id`; returns `newId` and the copy's depth-first `index` |
| `block.convert` | `id`, `to` (`paragraph`, `heading`, `quote`, `code` or `list`), `level` (required for `heading`), `language` (for `code`), `ordered` (for `list`); converts the block in place and echoes `from` and `to`; heading children and list items become top-level or following paragraphs; same-kind and unsupported pairs are rejected |
| `block.swap` | `id`, `target` (both top-level block addresses); exchanges the two blocks' positions, subtrees travelling with them; same, nested or unknown blocks are rejected |
| `block.setTextCase` | `id`, `case` (`upper`, `lower` or `title`); rewrites the block's own text only, so nested blocks and table cells keep theirs; returns `changed` run count |
| `table.setCellSpan` | `table`, `row`, `column` (top-left grid column), `colspan`, `rowspan` (1–65535); keeps the anchor's content and drops the cells the span covers in that row, `1x1` unmerges |
| `table.setCell` | `table`, `row`, `column`, `text` |
| `table.insertRow` | `table`, `row`, `cells?` (must match the grid width) |
| `table.deleteRow` | `table`, `row` (last row rejected) |
| `table.moveRow` | `table`, `row` (zero-based), `index` (zero-based target, equal to the row count to move to the end); rows move across the head, body and footer bands, which keep their row counts; cells keep their spans, so a moved `rowspan` cell can misalign a merge and needs explicit span fixes afterwards |
| `table.duplicateRow` | `table`, `row` (zero-based); deep-copies a row directly after the source inside the same band; the copy gets fresh cell content, so editing one copy leaves the other untouched |
| `table.insertColumn` | `table`, `column`, `cells?` (one per row) |
| `table.deleteColumn` | `table`, `column` (last column rejected) |
| `table.moveColumn` | `table`, `column` (zero-based grid column), `index` (zero-based target within the same column count); the whole column moves in every row, and a table with spanning cells is refused |
| `table.duplicateColumn` | `table`, `column` (zero-based); deep-copies the column directly after itself in every row; the copy gets fresh cell content, and a table with spanning cells is refused |
| `template.fill` | `values: { [key]: string \| number \| boolean }` (non-empty) |

`block.duplicate` deep-copies the addressed block and its whole subtree with fresh node ids, then inserts the copy directly after the source in the same container (or at the top level when the source has no container). Inline content, styles and table structure are copied; asset references stay shared. `table.*` indices are zero-based: `table` counts document tables, `row` counts head, body and foot rows in order, `column` is a grid column. Inserted cells use `colspan`/`rowspan` 1, and an inserted column adds one grid column to every row.

`template.fill` replaces `{{key}}` and `{{ key }}` in titles, paragraphs, list items and table cells. Unknown placeholders stay verbatim. One fill batch advances the revision once.

`document.replaceText` matches inside one inline run, so styles and links never split. With `regex: true`, `find` is a Rust regular expression and `replace` expands `$1`/`$name` capture groups; `caseSensitive: false` compiles it with the case-insensitive flag, and `wholeWord` is rejected because boundaries belong in the pattern. `replace()` on the session accepts the same options.

## Key types and files

| Name | Where | Notes |
| --- | --- | --- |
| `OpenWord` | `src/open-word.ts` | Session class; sync constructor; async methods |
| `Document` / `DocumentSummary` | `src/types.ts` | `id`, `revision`, `title`, `sections`, `paragraphs`, `tables` |
| `DocumentCapabilities` | `src/types.ts` | `capabilities()` result |
| `EditOperation` | `src/types.ts` | Discriminated union above |
| `EditReport` | `src/types.ts` | `document`, `revision`, `results[]` |
| `FindHit` | `src/types.ts` | `blockId`, `blockIndex`, `path`, `start`, `end`, `text` |
| `ReplaceReport` | `src/types.ts` | `replaced`, `affected[]`, `document`, `revision` |
| `InspectReport` | `src/types.ts` | `passed`, `checkerVersion`, `issues[]` (no aesthetic score) |
| `StatsReport` | `src/types.ts` | Blocks, paragraphs, headings, tables, rows, words, characters, reading minutes |
| `DocumentOutline` | `src/types.ts` | Nested `OutlineItem[]` with `section-N` ids |
| `OpenWordError` | `src/errors.ts` | Stable `code`, typed `params`, `recoverable`, `details`; built only through typed factories |
| Commands | `src/cli.ts` | Maps each command onto one session method |
| Format registry | `src/formats.ts` | Classification only, not a support claim |

## Stable error codes

| Code | Meaning |
| --- | --- |
| `session/disposed` | The session was disposed; create a new instance |
| `session/argument-invalid` | Bad or missing argument; often also a failed undo/redo step count |
| `session/budget-exceeded` | A declared resource budget was exceeded during import |
| `document/not-found` | No document is open, or the handle is unknown |
| `document/revision-conflict` | `expectedRevision` did not match the live revision |
| `object/not-found` | The addressed block or object does not exist |
| `object/unsupported` | A known object or mode is not supported (for example a non-append merge) |
| `format/unsupported` | The format has no route in this build |
| `format/invalid` | The file could not be read, parsed or written |
| `capability/not-implemented` | No native binding is installed, so the capability cannot run |
| `binding/failure` | A local or upstream failure outside the contract; keeps the original code and text as payload |

`OpenWordError` cannot be built with a free code. Product code calls the typed factories (`argumentInvalid`, `sessionDisposed`, `documentNotFound`, `objectUnsupported`, `notImplemented`, `bindingFailure`), and the binding path goes through `fromWire`, which keeps a known code with its frozen payload, sends an unknown code or a malformed payload to `binding/failure`, and never parses the message for a code. Published codes stay stable; only copy changes with the locale.

## Repository map

- `projects/crates/model` — `open-word-document`: routing, inspection, edits, replace, outline, merge, export dispatch.
- `projects/crates/napi` — `open-word-napi`: Node-API exports and the WebView host.
- `projects/packages/open-word` — `@wae/open-word`: CLI, SDK, types, errors, format registry, GUI host.
- `projects/packages/open-word-ui` — VMZ studio source, staged into `dist/gui`.
- `projects/packages/open-word-skills/skills/open-word/SKILL.md` — agent workflow guidance.
- `projects/packages/open-word-<platform>-<arch>` — prebuilt addon packages, installed as optional dependencies.
- `projects/sites/homepage` — product homepage (VMZ).
- `documentation/README.md` — build, release and CI details.

## Guardrails

- Never infer support from a method name, command, extension or file name. Call `capabilities()` first.
- Do not add a parser, writer, XML, ZIP, style or conversion implementation to this repository; those belong to the pinned engine.
- `open()` accepts `intent: 'edit'` only. `template` and `read` intents reject with `format/unsupported`.
- `create --template` starts from any document `open` accepts and only applies optional title/author; it is not a template engine.
- PDF import is partial, and PDF export is a non-editable projection. Do not claim a PDF can be reopened for editing.
- RTF is partial in both directions. Report `import.rtf.*` and `export.rtf.*` loss codes instead of presenting the result as lossless.
- Undo/redo history is session-local, capped at 50 mutations, and never stored in `.oword`. A fresh CLI process starts with empty history.
- `merge` supports `mode: 'append'` only; it deep-copies the donor's blocks with fresh ids and keeps its section structure.
- SDK `save()` defaults to `overwrite: false`; SDK `export()` defaults to overwriting unless `overwrite: false` is passed. The CLI refuses an existing target unless `--overwrite` is given.
- Do not claim a check ran, fabricate previews, or flatten pages to hide editability problems.
