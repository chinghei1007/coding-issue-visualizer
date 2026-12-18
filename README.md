# Visualizer

JSON-driven folder that stores code-review problem batches for the SpringBootIJ project,
plus a small web UI that renders them.

## Running the UI

```bash
cd coding-issue-visualizer
PORT=4199 npm start  # http://127.0.0.1:4199
```

The compiled `styles.css` is committed, so running the UI does not require `npm install`. The server uses only Node built-ins.

- `npm start` runs `node server.js`.
- `npm run dev` runs `node --watch server.js` and reloads the server when files change.
- Override the port with `PORT=8080 npm start`.

### Editing styles

The UI remains vanilla JavaScript. Its styles are organized as SCSS partials in
`scss/`: `styles.scss` imports the theme, shared styles, individual UI components,
and responsive rules. Edit those files rather than the generated `styles.css`.

```bash
npm install            # install the Sass development dependency
npm run build:css      # compile SCSS to styles.css
npm run watch:css      # rebuild automatically while editing
```

Commit the generated `styles.css` alongside SCSS changes so `npm start` continues
to work without a build. In `scss/_theme.scss`, edit the dark and light primary,
container, button, text, success, and warning colors. Translucent accent and
status variants are calculated from those base colors; other surface, text, and
category values are explicit to preserve the current palette and contrast. The
CSS variables remain available to the existing theme toggle. After changing
colors, check text and control contrast in both themes.

### Endpoints

| Route | Returns |
| --- | --- |
| `GET /` | `index.html` |
| `GET /styles.css`, `/app.js` | page assets |
| `GET /api/batches` | summaries of every `batch-*.json` file |
| `GET /api/batches/<file>` | one full batch |

Static requests that resolve outside this folder are rejected with `403`.

### Layout

Master–detail, two panes:

- **Sidebar (sticky)** — search box, category filter chips, color-coded records,
  and a pager (`PAGE_SIZE = 6` in `app.js`).
- **Detail pane** — the selected record: problem, ordered fix aspects, code
  snippets and markdown notes. Each snippet can have its own title, file path,
  placement instructions, collapse control and copy button. A snippet is labeled
  as a complete file or an excerpt; older unlabeled snippets are marked as legacy.
  Each `fix_aspects` entry expands to show its `fix` markdown; notes and the problem
  text are always visible. Bulk aspect controls appear when there are at least two aspects.

The most recent numbered batch opens by default; use the heading to switch batches.
Batch 1 is a historical review, and later batches may supersede its recommendations.

On screens up to 900px wide, selecting a record opens its detail and hides the list; Back returns to the list. On wider screens both panes are visible. Keyboard: `j` / `↓` and `k` / `↑` move the selection within the current page.

## Contents

- `README.md` — how to use the JSON, how the content should be generated, and how to modify the JSON.
- `package.json`, `server.js` — the `npm start` server that serves the JSON to the page.
- `index.html`, `styles.css`, `app.js` — the web UI; `scss/` contains the stylesheet source.
- `batch-01-entity-design-review.json` — Batch 1: all issues raised in this conversation, grouped into one batch.
- `batch-02-entity-and-schema-review.json` — Batch 2: current findings, exercises, and the database-backed question-type design.
- `batch-03-entity-to-controller-guide.json` — Batch 3: ordered lessons from entity mappings through repositories, services, controllers and tests.
- `batch-04-repository-setup-guide.json` — Batch 4: lessons 1–11 restored from the archive; lessons 12–20 reconstructed from Batch 5 and the SpringBootIJ learning tracker.
- `batch-05-repository-practice-guide.json` — Batch 5: completed repository review and worked answers.
- `batch-06-service-learning-plan.json` — Batch 6: service roadmap, annotated examples, current questionnaire practice, list-versus-single-result guidance and links to Batch 5.
- `batch-07-service-coverage-and-next-services.json` — Batch 7: current service compile status, Batch 6 review statuses, the remaining service map, which services to merge, and the next service exercises.
- `archive/batch-04-before-refresh-20261211T053000Z.json` — saved copy of Batch 4 from before its refresh.
- `examples/relationship-proposal/` — standalone example entities for the proposed teacher, department, group and student relationships; these are not application source files.

## Batch file format

Each batch is one JSON file, named after the batch title:

`batch-<batch-number>-<batch-title>.json`

### Root fields

- `batch` (number): batch number. Increments for every new batch.
- `timestamp` (string): ISO timestamp of when the batch was created. A new batch gets a new timestamp.
- `title` (string): human readable title of the batch.
- `source` (string): where the problems came from.
- `kind` (optional string): `guide` displays records as lessons and fix aspects as learning steps; older batches use the issue view.
- `records` (array): the problem records of this batch.

### Record fields

- `record_id` (number or string): unique id inside the batch. Use an integer for an original issue and a string such as `"3_1"` for a follow-up to issue 3. Keep follow-ups next to their parent in the array.
- `batch` (number): batch number the record belongs to.
- `category` (string): problem category, e.g. Identity, Relationships, Questionnaire, Schema.
- `problem` (string): markdown text describing the problem.
- `fix_aspects` (array): ordered fix aspects with `logical_step`, `aspect` and `fix`.
- `code_snippets` (optional array): each object has `title`, `file`, `placement`, `kind`, and `code` strings. `kind` is `full_file` only when the snippet contains a complete file; use `excerpt` for a partial file. `file` and `placement` identify exactly where the code belongs.
- `code_snippet` (optional string): the older single-snippet format, still supported. Its historical `code_snippet_marked_complete` flag described the size of a unit of work, not necessarily a complete file, so the UI labels it as a legacy snippet.
- `markdown` (string): free-form markdown notes allowed directly in the JSON values.
- `review_status` and `status_note` (optional strings): the current review of a historical issue. The original finding remains available for context.

For example:

```json
"code_snippets": [
  {
    "title": "Field mapping",
    "file": "src/main/java/example/Example.java",
    "placement": "Inside Example, replace the existing field.",
    "kind": "excerpt",
    "code": "private String name;"
  }
]
```

## How to use

1. Ask about a new issue or topic.
2. A new batch starts: the number increments, the timestamp updates, and a new file named after the batch title is created.
3. Convert each listed problem into its own record, grouped by theme when related.

## How to generate content

- One record per problem.
- When an original issue has been addressed, mark it resolved and keep any distinct remaining work as numbered follow-ups (for example, `3_1`, `3_2`) in the same batch.
- Order fix aspects by logical flow (dependency order of fixes).
- Add labeled snippets only when helpful. Include exact paths and placement instructions; mark a snippet `full_file` only when it really is the complete file. For exercises, explain the task without including the answer until a later batch.

## How to modify

- Add an aspect: append to `fix_aspects` with the next `logical_step`.
- Rework a fix: edit the `fix` text or add new aspects.
- Add code examples: append objects to `code_snippets`; use `excerpt` or `full_file` to describe their scope.
- Start a new batch: increment `batch`, refresh `timestamp`, create `batch-<n>-<new-title>.json`.

## Batch 01 summary

See `batch-01-entity-design-review.json` for the grouped records.
