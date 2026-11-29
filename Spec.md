# Emperor's PoV Work OS — AI Agent Build Specification

**File to place at:** `SPEC.md` in the project root.
**Intended reader:** An AI coding agent (Qwen Coder in chat.qwen.ai, or equivalent).
**Status:** Locked for v1. Changes require a re-agreement with the user.

---

## 1. What this is

A local-first personal work operating system for a **single user** (the project owner). It is a daily planner with a radial mind map as its primary surface, backed by a lightweight hierarchical data model (R-IDEAS) that accretes over time, plus a Panchangam engine that suggests daily time blocks.

**This is not:** a task manager, a team tool, a shipped product, a SaaS, a multi-user app, a mobile app, or a knowledge base. Do not build features that assume any of those.

**Constraints:**
- Single user. No auth, no accounts, no sync, no server-side code, no cloud services, no telemetry.
- Local-first. All data in the browser's IndexedDB.
- No build step. No Node.js, no npm, no bundler, no transpiler, no package manager.
- No shipping concerns. Maintainability for one person is the bar.
- Vanilla JavaScript with native ES modules. No React, Svelte, Vue, or other frameworks.
- Third-party libraries live as plain `.js` files in `vendor/` (provided by the user).
- Build incrementally, step by step (see §7). Do **not** build Steps B–H before Step A works and is verified by the user.

---

## 2. Tech stack (locked)

| Layer | Choice |
|---|---|
| Language | Vanilla JavaScript, **native ES modules** (`<script type="module">`, `import`/`export`) |
| Build tool | **None.** No bundler, no transpiler, no npm, no `package.json`. |
| Local dev server | `python -m http.server 8000` (Python 3). Any static file server works. |
| Online hosting / test | **GitHub Pages**, served from `main` branch root. |
| Graph rendering | `vendor/cytoscape.min.js` — **local file, provided by user** |
| Styling | `vendor/tailwindcss.js` (runtime) — **local file, provided by user**; plus plain CSS in `styles/` |
| Persistence | **Native IndexedDB**, wrapped in a small helper (`src/db/idb.js`, ~80 lines) |
| IDs | `crypto.randomUUID()` (native). Order by `created_at` where stable order matters. |
| Dates | Native `Date`, stored as ISO strings. |
| Tests | A single `tests.html` at the repo root that imports pure functions and prints pass/fail. No framework. |

**Explicitly forbidden:** `package.json`, `node_modules/`, `vite`, `webpack`, `parcel`, `rollup`, `vitest`, `jest`, `idb` npm package, `ulid` npm package, any `npm install`, any `npm run`, TypeScript, JSX, import maps, CommonJS (`require`), bare specifiers in `import` statements.

**Required:** every `import` is a **relative path with an explicit `.js` extension**. Example: `import { weight } from '../core/weight.js';`. This is a hard requirement — no exceptions.

---

## 3. Repo layout (locked)

```
/workos
├── SPEC.md                    ← this file
├── index.html                 ← the app entry point
├── tests.html                 ← pure-function tests; open in browser
├── README.md                  ← how to run, how to deploy
├── .nojekyll                  ← empty file; required for GitHub Pages
├── vendor/
│   ├── cytoscape.min.js       ← provided by user, do not modify
│   └── tailwindcss.js         ← provided by user, do not modify
├── references/
│   ├── mindmap-prototype.html ← for reference only, do not import
│   └── panchanga-prototype.html
├── src/
│   ├── main.js                ← entry: <script type="module" src="./src/main.js">
│   ├── db/
│   │   ├── idb.js             ← tiny promise wrapper around IndexedDB
│   │   ├── schema.js          ← open DB, create stores, create indexes
│   │   └── repo.js            ← getOrCreateDay, hydrateDay, putNode, deleteNode, rolloverFromPrevious
│   ├── core/
│   │   ├── id.js              ← uid() wrapper around crypto.randomUUID()
│   │   ├── node.js            ← node type enum, defaults, validation
│   │   ├── weight.js          ← pure: weight engine
│   │   ├── propagate.js       ← pure: completion() and effort()
│   │   └── rollover.js        ← pure: shouldRollover, shouldFadeToInbox
│   ├── panchanga/
│   │   ├── engine.js          ← lifted from panchanga prototype; pure computePanchangam()
│   │   └── rules.js           ← choghadiya → work-type matching
│   └── ui/
│       ├── map.js             ← radial layout, label overlay, drag, inline edit
│       ├── center.js          ← day center node rendering
│       ├── sack.js            ← SVG overlay membrane + spill tray
│       ├── panel.js           ← node detail panel
│       ├── inbox.js
│       └── builder.js
└── styles/
    ├── base.css
    └── map.css
```

**`index.html` in full** (this is the entire "build system"):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Work OS</title>
  <script src="./vendor/tailwindcss.js"></script>
  <script src="./vendor/cytoscape.min.js"></script>
  <link rel="stylesheet" href="./styles/base.css">
  <link rel="stylesheet" href="./styles/map.css">
</head>
<body>
  <div id="app"></div>
  <script type="module" src="./src/main.js"></script>
</body>
</html>
```

Do not add a `package.json`. Do not add a bundler. Do not add a manifest. The repo *is* the app.

---

## 4. Architectural locks (do not re-litigate)

These decisions were made after extensive discussion. **Do not change them** unless the user explicitly overrides.

1. **`day` is a node type.** The center of each day's map is a row in `nodes` with `type='day'`. It carries the day's stats. It is not a special case in the data model.
2. **The map contains only `A` (Action) and `S` (Sub-action) nodes.** Ancestors (`E`, `D`, `I`, `G`, `R`) never appear on the map. The breadcrumb (on the node's detail panel) is the only hierarchy surface on the map.
3. **Attachment is lazy and bottom-up.** `A` nodes are captured first, then attached to a parent (`E`, `D`, `I`, or `G`) later via the node's detail panel. Do not gate capture on hierarchy.
4. **Back-propagation propagates TWO things, as separate functions:**
   - `completion(node, tree)` → 0–100, weighted average of children.
   - `effort(node, tree)` → aggregate of `{ gu, minutes, complexity_avg, load_avg }`.
   They are different. Both must exist. Both are pure functions in `src/core/propagate.js`.
5. **Weight is derived, never entered.** `weight = (est_minutes / 30) × load_factor`, where `load_factor` = low 1, med 1.5, high 2, deep 3. Unit = GU. Integer only (round to nearest).
6. **No color codes for semantics.** Encode with texture, border style, arc, size, radial fill, halo icon. Color may be used for grouping only if the user later asks.
7. **Radial layout only.** No horizontal/tree layouts.
8. **Tests are a browser page, not a framework.** `tests.html` imports pure functions and prints pass/fail. No test runner, no CI.
9. **No cross-links, no relationship types, no dot voting, no thinking prompts, no modes** (diverge/converge).
10. **Rollover is part of the day map (Step A).** Unfinished `A`/`S` from yesterday appear on today's map on first open, in a visually distinct "carried over" cluster.
11. **Inbox is the capture term.** Use "inbox", not "backlog".
12. **The user is the only user.** No accessibility features beyond what comes free. No empty states beyond the minimum. No onboarding.
13. **Panchangam is computed offline** in `src/panchanga/engine.js`. No external API calls. Cache results in IndexedDB.
14. **Fading is a state, not a deletion.** Nodes are marked `stage='faded'`. They remain in the DB and can be un-faded.

---

## 5. Data model (IndexedDB)

Three object stores in v1. Do not add more until the user asks.

### 5.1 `days` store (key: `id`)

```js
{
  id: '<uuid>',              // also the id of the 'day' node in the nodes store
  date: 'YYYY-MM-DD',        // unique index
  energy: null,              // 1–5, optional
  target_gu: null,           // integer, optional
  tare_gu: null,             // integer, optional
  carried_gu: 0,             // computed at close
  completed_gu: 0,           // computed at close
  closed_at: null,           // ISO timestamp or null
  auto_rolled_over: false,
  intention: '',             // optional one-liner
  created_at: '<iso>',
  updated_at: '<iso>'
}
```

Indexes: `date` (unique), `closed_at`.

### 5.2 `nodes` store (key: `id`)

```js
{
  id: '<uuid>',
  type: 'role' | 'goal' | 'initiative' | 'deliverable' | 'effort'
      | 'action' | 'sub_action' | 'day',
  parent_id: null | '<uuid>',   // R-IDEAS parent; null for roles and days
  day_id: null | '<uuid>',      // if this node is on a day's map, the day's id
  title: '',
  note: '',                     // long-form execution context
  url: '',                      // external link
  file_ref: '',                 // local file reference string (we do not store the file)
  complexity: null,             // 1–10, optional
  load: null,                   // 'low' | 'med' | 'high' | 'deep', optional
  est_minutes: null,            // integer, optional
  urgency: null,                // 1–5, optional
  importance: null,             // 1–5, optional
  stage: 'inbox',               // see stage enum below
  completion: 0,                // 0–100, manual for leaves, computed for parents
  metric_current: null,         // goals only
  metric_target: null,          // goals only
  fulfillment_rating: null,     // roles only, 1–5
  review_by_date: null,         // YYYY-MM-DD, optional
  roll_forward_target: null,    // YYYY-MM-DD, optional
  roll_forward_count: 0,
  carried_over_from: null,      // YYYY-MM-DD, if on today's map but was on a previous day
  map_x: null,                  // optional manual position (v1: unused, radial layout)
  map_y: null,
  map_order: 0,                 // sort order among siblings on the map
  faded_at: null,
  created_at: '<iso>',
  updated_at: '<iso>',
  last_touched_at: '<iso>'
}
```

Indexes: `type`, `parent_id`, `day_id`, `stage`, `review_by_date`.

**Stage enum:** `inbox` | `planning` | `committed` | `executing` | `review` | `acceptance` | `completed` | `faded` | `archived`.

**Do not store `weight`.** Compute it on read from `est_minutes` and `load`.

### 5.3 `panchangam` store (key: `date`)

```js
{
  date: 'YYYY-MM-DD',
  tithi: '', vara: '', nakshatra: '', yoga: '', karana: '',
  sunrise: 'HH:MM', sunset: 'HH:MM',
  choghadiya: [
    { start: 'HH:MM', end: 'HH:MM', name: '', quality: 'good'|'mid'|'bad' }
  ],
  rahu_kalam: { start: 'HH:MM', end: 'HH:MM' },
  computed_at: '<iso>'
}
```

Cache these per date. Do not recompute on every read.

### 5.4 Settings (localStorage, not IndexedDB)

Key `workos.settings`:

```js
{
  latitude: 12.9716,
  longitude: 77.5946,
  timezone: 5.5,
  city_label: 'Bengaluru'
}
```

---

## 6. Node type rules

- **Roles** (`R`): top of hierarchy. `parent_id=null`. Have `fulfillment_rating`.
- **Goals** (`G`): child of role (or null). Have `metric_current`, `metric_target`.
- **Initiatives** (`I`): child of goal. Groups deliverables.
- **Deliverables** (`D`): child of initiative. Decomposes into efforts.
- **Efforts** (`E`): child of deliverable. Decomposes into actions.
- **Actions** (`A`): child of effort OR attached directly to goal/initiative/deliverable, OR no parent (unattached). Appears on day map.
- **Sub-actions** (`S`): child of action. Appears on day map, nested under its action.
- **Day** (`day`): `parent_id=null`, `day_id=itself`. One per date. Is the center of the map.

**Attachment rules:** an `A` can attach to any of `E`, `D`, `I`, `G` (but not to another `A` — use `S` for that; and not directly to `R` — `A` should attach through a `G`). An `S` must attach to an `A`. Enforce this in validation in `src/core/node.js`.

---

## 7. Build sequence

Build **one step at a time**. Do not proceed to the next step until the current step is functional and the user has confirmed it works.

| Step | Deliverable | User-visible outcome |
|---|---|---|
| **A** | Day map skeleton + rollover | Open the app, see today's map with a center node; add `A` children; rollover from yesterday works; reload persists |
| **B** | Weight engine + sack | Center shows carried/target GU; sack membrane visualizes 4 stages; spill tray appears when over |
| **C** | Inbox + attachment + breadcrumb | Pull `A` from inbox; attach `A` to an `E`/`D`/`I`/`G`; see breadcrumb |
| **D** | R-IDEAS builder + back-propagation | Tree view to create/edit hierarchy; completion and effort roll up |
| **E** | Hierarchy lenses | `I` view (roadmap), `D` view (kanban of `E`), `E` view (kanban of `A`) |
| **F** | Panchangam | Time ring overlay; halo icons; alignment score |
| **G** | Close-day + weekly review | Weigh-out, per-item decisions, weekly insights |
| **H** | Polish + backlog + fade | Backlog capture with review-by dates; fade state; list view |

**If the user says Panchangam is their daily hook**, offer to swap: A → F → B → C → D → E → G → H.

---

## 8. Step A — detailed spec (build this first)

### 8.1 Goal

A usable daily planner. Open the app on any date, see a radial mind map centered on that day, add children (`A` nodes) with minimal properties, drag them around, edit inline, rollover from previous days. Reload the page — everything persists. This is usable to the user as their daily driver even without weight, sack, hierarchy, or Panchangam.

### 8.2 What to build

**App shell** (`index.html` + `src/main.js`):
- Full-screen layout. No header bar with twenty buttons.
- Top: minimal strip with date navigation (`‹ [date] › [Today]`), a "Close day" button, and a "Panchangam" button (stub that does nothing yet — the point is the slot).
- Main: the radial map fills the viewport.
- Side: a detail panel that slides in when a node is selected.

**Map canvas** (`src/ui/map.js`):
- Port from `references/mindmap-prototype.html`:
  - `radial(ccw)` layout function — lift intact.
  - `dims(n)` and `wrapLines()` label sizing — lift.
  - HTML label overlay pattern: `.elabel` CSS + `buildLabels()` + `posLabels()` — lift.
  - `startEdit()` / `finishEdit()` inline editor — lift.
  - `pushUndo()` / `doUndo()` / `doRedo()` — lift.
  - `esc()` — lift.
  - Import/export JSON pattern — lift, adapt to schema.
- **Do NOT port:** `color`, `mark` (except `done` if used), `conf`, `votes`, `links`, `ty`, `PROMPTS`, `askChild`, `insertParent`, `focusOn`, `linkFilter`, `renderOQ`, `renderDots`, `dir` selector, `tidy`, horizontal layouts.
- **Add:** the center node is the day (a distinct visual — larger, subtly distinct background, shows date + energy + GU numbers).
- **Add:** edge from center to each `A` child; edges from `A` to its `S` children.

**Renderer input contract:** the map renderer takes `{ nodes: {id: node}, root: dayId, day: {...}, panchangam: {...} | null }` — a hydrated view of the day, not the DB directly. `hydrateDay(date)` in `src/db/repo.js` builds this shape.

**Data layer** (`src/db/`):
- `schema.js`: `openDB` creates `days`, `nodes`, `panchangam` stores with the indexes in §5.
- `idb.js`: minimal promise wrapper (`openDB`, `get`, `getAll`, `put`, `delete`, `getAllFromIndex`). ~80 lines.
- `repo.js`:
  - `getOrCreateDay(date) → day`
  - `getDayNodes(dayId) → nodes[]` (all nodes on that day's map, including `A` and `S`)
  - `putNode(node) → node`
  - `deleteNode(id) → void` (cascade children)
  - `hydrateDay(date) → { nodes, root, day, panchangam }`
  - `rolloverFromPrevious(date) → { carried: number }` (see §8.4)

**Detail panel** (`src/ui/panel.js`):
- On node select, shows editable fields:
  - Title (text input)
  - Note (textarea)
  - URL (text input + open button)
  - File reference (text input — a path or reference string; we do not upload files)
  - Complexity (1–10, optional)
  - Cognitive load (select: low/med/high/deep, optional)
  - Estimated minutes (number, optional)
  - Urgency (1–5, optional)
  - Importance (1–5, optional)
  - Stage (select; default `committed` for `A`/`S`)
  - Completion (0–100, leaves only)
  - Breadcrumb placeholder (renders nothing until Step C — but reserve the space)
- Autosave on blur / on change. **No "Save" button.**

**Keyboard shortcuts** (ported from prototype, trimmed):
- `Tab` — add child (`S` if parent is `A`; `A` if parent is day)
- `Enter` — add sibling
- `F2` / double-click — rename inline
- `Delete` — delete (confirm if it has children)
- `Space` — collapse/expand
- Arrow keys — navigate
- `Ctrl+Z` / `Ctrl+Y` — undo/redo
- `Esc` — deselect

**Rollover** (`src/core/rollover.js` + called from `src/main.js`):
- On app open (or date change), call `rolloverFromPrevious(today)`.
- For each `A`/`S` with `day_id = previous day`, `stage != 'completed'`, and not already carried:
  - If `roll_forward_count >= 3`: move to inbox (`day_id=null`, `stage='inbox'`, `review_by_date = today + 7`). Do not carry to today's map.
  - Else: set `day_id = today`, `carried_over_from = previous date`, `roll_forward_count += 1`.
- The map renders carried-over nodes in a visually distinct cluster (slightly dimmed, "carried over" tag in the label).

**Explicitly deferred from Step A:**
- Sack membrane (Step B).
- Weight meter on the center node beyond showing `target_gu` (Step B).
- Inbox UI (Step C) — but the data model supports it, and rollover already moves items to it at 3 days.
- Attachment to hierarchy (Step C).
- Panchangam (Step F).
- Close-day flow (Step G) — but `rolloverFromPrevious` already handles the skip case.

### 8.3 Acceptance criteria for Step A

The user can:
1. Serve the app (`python -m http.server 8000`), open `http://localhost:8000`, see today's date in the center.
2. Add an `A` child by pressing `Tab` on the center. Give it a title.
3. Add an `S` child by pressing `Tab` on the `A`.
4. Edit the `A`'s note, URL, complexity, load, minutes, urgency, importance via the detail panel.
5. Drag the `A` around; the radial layout settles cleanly without overlaps.
6. Reload the page — everything persists (IndexedDB).
7. Navigate to yesterday (`‹`) — see yesterday's map.
8. Open today again — with no changes to yesterday, today's map shows yesterday's unfinished `A`/`S` in a "carried over" cluster.
9. Undo (`Ctrl+Z`) reverts the last change.
10. Delete an `A` — its `S` children are deleted too.
11. `tests.html` runs and shows pass/fail.

If any of these fail, fix before moving to Step B.

### 8.4 Edge cases Step A must handle

- **First ever open (empty DB):** create today's day node, blank map with center.
- **Day with no children, day with many children, day with 3 levels deep:** the radial layout must not overlap.
- **Rollover when yesterday is empty:** no carried-over cluster.
- **Rollover when yesterday had a completed `A`:** completed items do not carry.
- **Rollover when an item has been carried 3 times:** moves to inbox, does not carry a 4th time.
- **Node with no `load` or `est_minutes`:** weight is `null`; does not break the map or count toward any total.
- **Node with `parent_id` set but `day_id=null`:** does not appear on the map (lives in the builder once Step D exists; for now, nowhere).

---

## 9. Steps B–H — forward context only

**Do not build these yet.** Included so Step A decisions do not accidentally block them.

**Step B — Weight + sack:**
- `src/core/weight.js` with the formula from §4.5.
- Center node displays `carried_gu / target_gu` and `tare_gu`.
- Sack membrane = SVG overlay around the center. Four stages: settled (0–70%), taut (70–90%), strain (90–100%), tear (>100%). Hover preview on drag-in. Over-capacity items marked with ▲ and listed in a collapsed 'over' section in the detail panel. No SVG overlay, no membrane, no tray, no animation."
- Spill tray = items whose cumulative weight exceeds the target are visually separated below/outside the membrane.
- Energy check-in on the center node sets a suggested `target_gu`.

**Step C — Inbox + attachment:**
- Inbox view = list of `A`/`S` with `stage='inbox'` and `day_id=null`.
- "Pull into day" = sets `day_id=today`, `stage='committed'`.
- "Attach to parent" = search modal over nodes of type `E`/`D`/`I`/`G`; sets `parent_id`. Attaching an `A` triggers back-propagation (Step D — the function can exist as a no-op until D).
- Breadcrumb renders on the detail panel: `R › G › I › D › E › A` with each segment clickable (opens the builder focused on that node, once Step D exists).

**Step D — R-IDEAS builder + back-propagation:**
- Tree view for `R → G → I → D → E → A → S`.
- Create / edit / reparent / delete.
- `src/core/propagate.js` with two functions: `completion(node, tree)` and `effort(node, tree)` as described in §4.4.
- Every `A`/`S` change recomputes ancestors up to `R`.
- Goal nodes display `metric_current / metric_target` (manual).
- Role nodes display `fulfillment_rating` (manual, weekly).

**Step E — Hierarchy lenses:**
- Viewing an `I`: roadmap of its `D`s with progress bars, drill down to `A`s.
- Viewing a `D`: kanban of its `E`s by stage, showing where effort is stuck.
- Viewing an `E`: kanban of its `A`s by stage.
- Borrow structure from SAFe (portfolio → program → team → sprint), but keep it visual and simple.

**Step F — Panchangam:**
- Lift engine from `references/panchanga-prototype.html` as a pure function `computePanchangam(date, location)` in `src/panchanga/engine.js`.
- Cache results in `panchangam` store.
- Time ring overlay on the map showing choghadiya bands (quality → texture).
- `src/panchanga/rules.js`: match node `load` to choghadiya `quality` — good → deep/high; mid → medium/admin; bad → low/rest/review. Halo icon on nodes whose scheduled band matches.
- Alignment score (0–100) computed weekly.

**Step G — Close-day + weekly review:**
- "Close day" button opens wrap-up modal: carried vs completed GU, per-item decisions (complete / tomorrow / next week / inbox / fade), bulk actions ("all to tomorrow", "all to inbox"), optional one-line reflection.
- Weekly review view: effort vs outcome per goal, aging nodes (14+ days), fade candidates, carried vs target GU, Panchangam alignment, closed vs unclosed days.

**Step H — Polish + backlog + fade:**
- Backlog view: all `A`/`S` not on any day and not in inbox, or with `review_by_date` set.
- Fade: mark `stage='faded'`, `faded_at`. Unfade: return to inbox.
- List view: flat, sortable, filterable.
- Minor visual polish on the map.

---

## 10. Reference materials

Two HTML prototypes are provided in `references/`. **Read them, do not import them.** They are single-file, use inline `<script>`, and use a different data model. Extract logic, not files.

### 10.1 `references/mindmap-prototype.html`

**Lift (copy the function body, adapt variable names):**
- `radial(ccw)` — the radial layout. The single most valuable function in the file.
- `dims(n)` and `wrapLines()` — label sizing.
- `bez(s, t)` and `bpath()` — edge geometry (for center-to-child and action-to-sub-action edges).
- `.elabel` CSS class — the HTML label overlay pattern. Also `buildLabels`, `posLabels`.
- `startEdit` / `finishEdit` — inline editor.
- `pushUndo` / `doUndo` / `doRedo` — snapshot undo.
- `esc()` — HTML escaping.
- `search()` / `reveal()` — search and reveal.
- `toMd()` — markdown export.
- The JSON import/export pattern in `$('b-export')` and `$('file').onchange`.
- The keyboard handler skeleton (structure only — replace the action set).

**Discard (do not port):**
- The `M.nodes` flat dict data model — replace with IndexedDB.
- `localStorage` persistence — replace with IndexedDB.
- `color` property and palette — conflicts with §4.6.
- `mark` (except possibly `done` as a completion indicator).
- `conf`, `votes`, `dots`, `mode`.
- `M.links`, `LT`, `ty`, `computeEV`, `renderOQ`, `renderDots`, `linkFilter`.
- `PROMPTS`, `askChild`, `insertParent`.
- `focusOn`.
- `dir` selector and horizontal layouts.
- `tidy`, `settleAll`, manual offsets (`n.off`) — the Day Map uses radial only in v1.
- The full toolbar (20+ controls) — replace with the minimal strip in §8.2.
- The multi-map selector (`maps` dropdown) — replace with date navigation.

### 10.2 `references/panchanga-prototype.html`

**Lift (Step F):**
- The entire astronomy calculation engine (inside its `<script>` block).
- Choghadiya band computation.
- Rahu Kaal, Yamaganda, Gulika, Abhijit Muhurta.
- Ayanamsha calculation.
- Sunrise/sunset calculation.
- City preset list — keep as defaults.
- The choghadiya data shape: `{ start, end, name, quality }` — reuse for the time ring.

Wrap as:

```js
// src/panchanga/engine.js
export function computePanchangam(date, { latitude, longitude, timezone }) {
  // returns { tithi, vara, nakshatra, yoga, karana, sunrise, sunset,
  //           choghadiya: [...], rahu_kalam: {...} }
}
```

**Discard:**
- The full-page layout (header, hero card, muhurtas card, positions card, timeline panel, upcoming panel).
- Print button, GPS button (keep GPS as an option in settings, not a prominent button).
- Settings modal (fold into the map's settings).
- `#upcomingPanel`, `#calPanel`.

**Adapt:**
- City config: wire the preset dropdown + optional GPS to `localStorage` (`workos.settings`).
- The timeline visualization: use the **data shape**, not the visual. The Day Map renders a radial time ring, not a horizontal timeline.

---

## 11. Anti-patterns (do not do these)

1. **Do not fork the prototype files.** Use them as reference; write new modules in `src/`.
2. **Do not build a repository abstraction layer** beyond plain functions in `repo.js`. No classes, no DI, no interface files.
3. **Do not add state management.** A `let currentDay = await hydrateDay(date)` in `main.js` is enough.
4. **Do not build the sack as a Cytoscape node.** Use SVG overlay (easier to animate the tear).
5. **Do not store computed values** like `weight` in the DB. Compute on read.
6. **Do not add features from the prototype** that aren't in this spec, even if they look nice.
7. **Do not proceed to Step B** until Step A passes its acceptance criteria (§8.3).
8. **Do not write tests for UI code.** Only pure functions (`weight.js`, `propagate.js`, `rollover.js`, `panchanga/engine.js`, `panchanga/rules.js`).
9. **Do not add auth, sync, cloud, telemetry, analytics, error reporting.**
10. **Do not use TypeScript, React, Svelte, or any framework.**
11. **Do not add an `edges` store.** `parent_id` on nodes is enough for v1. Cross-links are deferred.
12. **Do not use Tailwind's CDN URL** — use the local `vendor/tailwindcss.js`. Do not `npm install` anything.
13. **Do not over-engineer the detail panel.** Autosave on change. No Save button. No validation errors beyond blocking empty titles.
14. **Do not add a `package.json`, `node_modules/`, or any npm dependency.** The project runs on plain files served over HTTP.
15. **Do not use bare specifiers in `import`.** Every import is a relative path with an explicit `.js` extension. No import maps.
16. **Do not use `require()` or CommonJS.** ES modules only.
17. **Do not assume `file://` works.** ES modules require an HTTP origin. Serve with `python -m http.server` locally, GitHub Pages online.
18. **Do not add minification, tree-shaking, or bundle steps.** Raw files served to one user are fine.

---

## 12. How to verify each step

For each step, before reporting "done":

1. Start a local server: `python -m http.server 8000`. Open `http://localhost:8000`.
2. The app loads without console errors.
3. Run through the acceptance criteria for that step.
4. Open `http://localhost:8000/tests.html`. Confirm all pure-function tests pass (green).
5. Report to the user: what was built, what was skipped, what the user should test.
6. **Wait for the user's confirmation before starting the next step.**

---

## 13. Open questions (ask the user, do not assume)

Ask these before Step A:

1. **Radial direction.** Clockwise (first child at 12 o'clock, going clockwise) or anti-clockwise? Default: clockwise.
2. **Completion marker.** Should completed `A`/`S` show a checkmark glyph or just dim? Default: dim + small check.
3. **Rollover threshold.** Fixed at 3 days, or configurable? Default: 3, configurable later.
4. **Stage for new `A` from inbox.** When pulled from inbox into a day, `stage='committed'` or `stage='executing'`? Default: `committed`.
5. **Panchangam priority.** Should Step F move earlier (after A, before B)? Ask, because the user mentioned it as a motivation.
6. **Node title max length.** Default: no limit, wrap in the label.
7. **URL handling.** Open in new tab (`window.open`), or copy? Default: new tab.

Ask these before Step D:

8. **Can an `A` attach to a `G` directly?** (i.e., no `I` or `D` in between.) Default: yes.
9. **Can a `G` exist without a role?** Default: yes, `parent_id=null` is allowed.
10. **Fulfillment rating frequency.** Weekly prompt, or on-demand? Default: on-demand.

Ask these before Step F:

11. **Latitude/longitude.** Confirm the city preset or set custom.
12. **Choghadiya source.** Trust the lifted engine, or cross-check against a known reference for one date? Default: trust but verify one date with the user.

---

## 14. First action for the agent

1. Read this spec end to end.
2. Ask the user the open questions in §13 (only the "before Step A" ones).
3. Create the repo structure from §3 (folders, empty files where appropriate).
4. Write `index.html` exactly as in §3.
5. Write `.nojekyll` (empty), `README.md` (running and deployment instructions), `styles/base.css`, `styles/map.css` (minimal).
6. Assume `vendor/cytoscape.min.js` and `vendor/tailwindcss.js` will be provided by the user. If they are missing, print a clear console message and show a visible banner in the app explaining the missing files.
7. Set up the IndexedDB schema per §5 (`src/db/schema.js`, `src/db/idb.js`, `src/db/repo.js`).
8. Implement `hydrateDay(date)` and `getOrCreateDay(date)`.
9. Port the radial layout and label overlay from the mindmap prototype into `src/ui/map.js`.
10. Build the center node and the ability to add `A` children in `src/main.js` and `src/ui/map.js`.
11. Build the detail panel in `src/ui/panel.js` with the fields in §8.2.
12. Implement rollover per §8.4 (`src/core/rollover.js` + `rolloverFromPrevious` in `repo.js`).
13. Write `tests.html` with tests for `weight`, `completion`, `rollover` (initial set).
14. Run the acceptance criteria in §8.3 and report to the user.

**Do not start Step B until the user confirms Step A works.**

---

## 15. Glossary

- **R-IDEAS:** Roles, Initiatives, Deliverables, Efforts, Actions, Sub-actions. The hierarchy. (Goals sit between Roles and Initiatives.)
- **A / S:** Action / Sub-action — the only node types that appear on the day map.
- **E / D / I / G / R:** Effort / Deliverable / Initiative / Goal / Role — hierarchy nodes, not on the map.
- **Day node:** The center of the map. `type='day'`. Carries the day's energy, target GU, tare, closed status.
- **GU:** Gravity Unit. The weight unit. `weight = (minutes / 30) × load_factor`.
- **Sack:** The day's capacity. Visualized as a membrane; tears when over capacity.
- **Spill tray:** Where items beyond capacity go when the sack tears.
- **Breadcrumb:** The `R › G › I › D › E › A` path shown on the detail panel. The only hierarchy surface on the map.
- **Inbox:** Captured `A`/`S` with no day and no hierarchy. The entry point.
- **Rollover:** Moving unfinished items from yesterday's map to today's (or to inbox after 3 carries).
- **Panchangam:** The Vedic almanac (tithi, vara, nakshatra, yoga, karana, choghadiya, muhurtas).
- **Choghadiya:** Auspicious/inauspicious time bands within a day.

---

## 16. Running and testing (local + GitHub Pages)

### 16.1 Local

```bash
cd workos
python -m http.server 8000
# open http://localhost:8000
```

- No install, no build, no watch mode.
- Edit a file → save → refresh the browser.
- Tests: open `http://localhost:8000/tests.html`.
- **`file://` will not work.** ES modules require an HTTP origin.
- If Python 3 is not available on Windows, use any static server: `npx serve` (requires Node, not preferred), the VS Code "Live Server" extension, or `php -S localhost:8000`.

### 16.2 Online via GitHub Pages

This is the online test environment. It is the recommended way to test on other devices and to verify merged Qwen Coder PRs.

1. Push the repo to GitHub, **including** `vendor/cytoscape.min.js` and `vendor/tailwindcss.js`.
2. Repo → **Settings → Pages → Source: Deploy from a branch → Branch: `main` → Folder: `/ (root)` → Save.**
3. Wait ~30 seconds. GitHub shows the URL: `https://<username>.github.io/<repo>/`.
4. Open that URL. The app runs exactly as it does locally.
5. Tests: `https://<username>.github.io/<repo>/tests.html`.

**`.nojekyll` matters.** GitHub Pages runs Jekyll by default, which silently ignores paths that start with `_`. Adding an empty `.nojekyll` at the repo root disables Jekyll and prevents surprises.

**Data is per-origin.** IndexedDB on `localhost:8000` is separate from IndexedDB on `<username>.github.io`. Pick one as your "real" origin and stick to it. Recommendation: **GitHub Pages is the real one** so the app opens from any device without a local server. Use localhost for quick iteration.

### 16.3 The Qwen Coder + GitHub Pages loop

1. Qwen Coder in `chat.qwen.ai` receives the task ("Implement Step A from SPEC.md") and pushes a **PR** to `main`.
2. You review the PR on GitHub. Merge it.
3. GitHub Pages rebuilds automatically in ~30 seconds.
4. Refresh `https://<username>.github.io/<repo>/`. The feature is live. Test it in the browser.
5. If something is broken, return to Qwen Coder with a specific failure report ("Step A acceptance #8 fails: rollover cluster does not appear when yesterday had unfinished nodes"). It pushes a fix PR. Merge. Pages redeploys. Retest.

This is the whole loop. No `git pull`, no `npm install`, no terminal, no local server — **the deployed app is the test environment.** Use localhost only when you want to iterate on a branch before merging.

---

**End of spec.** Build Step A. Ask the open questions first. Do not proceed to Step B without confirmation.
