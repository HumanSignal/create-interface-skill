---
name: create-interface-skill
description: >-
  Generate HumanSignal Interfaces for Label Studio Enterprise: single-file
  JSX annotation screens that run in the sandboxed editor-shell iframe. Use when
  the user asks for a labeling UI, annotation screen, Document AI
  interface, data review workflow, or conversion of a React/Claude Design mockup
  into a Label Studio interface.
---
<!-- GENERATED from HumanSignal hs-platform services/lse/web/libs/interface-skills (FIT-2953). Do not edit here; edit the source modules — CI republishes on merge. -->

# Create Labeling Interface

Create a HumanSignal Interface: one JSX source file (`Screen.jsx`) whose final
expression is a parenthesized object literal with a `default` React component
and optional exports such as `getResults`, `parseResults`, `paramsSchema`,
`outputSchema`, and `hotkeys`.

This is the JSX-based Interfaces runtime. Do not use the older `<ReactCode>`
XML tag format unless the user explicitly asks for ReactCode.

## Source of truth

The files under `references/` are rendered from the **same modules** the
in-app "Create with Agent" assistant sends to its model. They are authoritative.
Follow their module contract, schema rules, pre-submit checklist, region
contract, and styling/accessibility requirements exactly.

## Step 1 — Resolve live authoring capabilities from Label Studio (Mandatory)

Before reading `references/` or writing `Screen.jsx`, run the bundled probe script
from the user's working directory so organization capabilities are pulled dynamically
from `<LABEL_STUDIO_URL>/api/interfaces/authoring-capabilities/` (with `/feature-flags/` fallback on
older releases). The probe script reads `LABEL_STUDIO_URL` / `LS_URL` and
`LABEL_STUDIO_API_KEY` internally from the shell environment or `.env`, keeping
credentials out of the conversation:

```bash
node "<dir-of-this-SKILL.md>/scripts/resolve-flags.mjs"
```

- **Follow the JSON state, Active References list, and Active Runtime Notes printed by `scripts/resolve-flags.mjs`.**
- **Existing pre-components interfaces stay OFF by default:** `scripts/resolve-flags.mjs` inspects the working directory's `*.ls-interface.json` sidecar and existing `Screen.jsx`. When an existing pre-components interface is detected (even if the server enables `interfaces_components`), the script keeps `interfacesComponentsEnabled: false` and prints a warning so existing layout, behavior, and annotation output format are preserved. Only adopt `window.InterfaceComponents` if the user explicitly asks to migrate — confirm the impact first, rerun `scripts/resolve-flags.mjs --interfaces-components` (or set `INTERFACE_SKILL_INTERFACES_COMPONENTS=true`), and summarize what changed plus any impact on existing annotations and the output format before syncing.
- **Switching Interface Components ON or OFF at any time:** If the user asks to enable or disable Interface Components mid-session, rerun `scripts/resolve-flags.mjs` with `--interfaces-components` (ON) or `--no-interfaces-components` (OFF), or tell the user they can set `INTERFACE_SKILL_INTERFACES_COMPONENTS=true` / `false` in their shell environment or local `.env` so the preference persists across editor restarts (including Cursor/GUI agents). When switching an existing pre-components screen ON, confirm layout/output impact first and summarize replacements before syncing.
- When `interfacesComponentsEnabled: true`, read `references/components-enabled/<module>.md` for the 7 dual-variant base modules (`core-contract`, `spatial-bounding`, `schemas-spatial`, `example-classification`, `example-ner`, `example-audio`, `styling-a11y`), and read `references/components-contract.md` plus matching component modules.
- When `scenariosEnabled: true`, also read `references/scenarios.md` and author `scenarios.js`.
- When `collectionEnabled: true`, include `references/collection-upload.md` for file-submission interfaces.
- **When capabilities cannot be read (offline / unset / auth error):** `scripts/resolve-flags.mjs` prints a **Warning** with the reason and leaves unverified capability booleans `false` so it never assumes unsupported features silently. **Do not treat a fallback warning as confirmation that Interface Components are off** — report the fallback reason and let the user configure `LABEL_STUDIO_URL` and `LABEL_STUDIO_API_KEY` themselves in their shell environment or local `.env` file before you rerun `scripts/resolve-flags.mjs`. **Never ask the user to paste or share an API key in chat, never read `.env` into model context, and never pass API keys as CLI arguments.** If the server cannot be reached and the user confirms Interface Components are enabled, rerun with `--capabilities-preset=ic` (or set `INTERFACE_SKILL_CAPABILITIES_PRESET=ic`). Only follow the Flag-OFF runtime notes when the server explicitly returns `interfaces_components: false` or Interface Components are explicitly disabled.

## Mandatory read order

1. Run `node "<dir-of-this-SKILL.md>/scripts/resolve-flags.mjs"` first.
2. Read `references/core-contract.md` (or `references/components-enabled/core-contract.md` when `interfacesComponentsEnabled: true`) end-to-end.
3. Read `references/schemas.md` and `references/styling-a11y.md` (or `references/components-enabled/styling-a11y.md` when `interfacesComponentsEnabled: true`). Every interface needs schemas and must support light **and** dark mode through design-system tokens.
4. Read the domain module(s) matching the request, and the matching complete example to adapt:

| Base Reference (Flag-OFF default) | Covers |
|---|---|
| `references/core-contract.md` | Response/output format, defensive coding, pre-submit checklist, edit tools, dynamic screen module, params, accessibility basics, and task-data access. *(use `references/components-enabled/core-contract.md` when `interfacesComponentsEnabled: true`)* |
| `references/text-spans.md` | Absolute-offset text highlighting, NER/entity spans, and selection-offset helpers. |
| `references/spatial-bounding.md` | Spatial region persistence, ShellRegion shape, visibility/lock state, AnnotationResult shape, image navigation & selection tools (select, pan, zoom, fit / 100%), and ranking/ordering (legacy DIY only when Interface Components are off). *(use `references/components-enabled/spatial-bounding.md` when `interfacesComponentsEnabled: true`)* |
| `references/video-frames.md` | Seek-safe HTML5 video FPS probing and stable frame counters for timeline navigation (FIT-2803). |
| `references/schemas.md` | inputSchema, outputSchema syntax, required output fields, dependsOn, and parseResults. |
| `references/schemas-spatial.md` | Multi-select image URLs, spatial keypoint schemas, and PDF OCR / bounding box schemas. *(use `references/components-enabled/schemas-spatial.md` when `interfacesComponentsEnabled: true`)* |
| `references/example-classification.md` | A full Sentiment Analysis / Text Classification screen module example. *(use `references/components-enabled/example-classification.md` when `interfacesComponentsEnabled: true`)* |
| `references/example-ner.md` | A full Named Entity Recognition (NER) screen module example. *(use `references/components-enabled/example-ner.md` when `interfacesComponentsEnabled: true`)* |
| `references/example-audio.md` | Audio/waveform time-span regions with shell relation anchors and correct serialization (FIT-2247). *(use `references/components-enabled/example-audio.md` when `interfacesComponentsEnabled: true`)* |
| `references/example-spatial.md` | A full Image Bounding Box / Spatial screen module example. |
| `references/video-timeline.md` | Probe real fps on load via EditorDeps.video, keep frame counts monotonic, and never clip annotation frames to a 24fps fallback (FIT-2804). |
| `references/styling-a11y.md` | Theme-aware tokens, typography, spacing, components, layout, and interaction/accessibility rules. *(use `references/components-enabled/styling-a11y.md` when `interfacesComponentsEnabled: true`)* |

### Capability-gated references (use ONLY when `scripts/resolve-flags.mjs` reports the capability is `true`)

| Reference | Required Capability | Covers |
|---|---|---|
| `references/collection-upload.md` | `collectionEnabled: true` | Submission schema marker, host-brokered upload engine, submission region round-trip, declarative x-ls-validation rules, and upload UX contract. |
| `references/components-contract.md` | `interfacesComponentsEnabled: true` | Sandbox access (lazy compound members, load()/isLoaded()), canonical region model, and Label Studio result round-trip shared by every component. |
| `references/label-picker.md` | `interfacesComponentsEnabled: true` | Label palette (classic <Labels>) that drives `activeLabels` / `labelColors` of every canvas. |
| `references/choice-group.md` | `interfacesComponentsEnabled: true` | Single / multi choice classification (classic <Choices>) serialized as a `choices` result. |
| `references/taxonomy-tree.md` | `interfacesComponentsEnabled: true` | Searchable taxonomy dropdown or inline tree with virtualized rows and selection badges, serialized as classic taxonomy paths. |
| `references/text-input.md` | `interfacesComponentsEnabled: true` | Free text / transcription (classic <TextArea>) for single task-level answers (use AnswerForm for perRegion, perItem, conditional, or multi-question screens), serialized as `textarea`. |
| `references/number-input.md` | `interfacesComponentsEnabled: true` | Numeric answer (classic <Number>) serialized as a `number` result. |
| `references/datetime-input.md` | `interfacesComponentsEnabled: true` | Date / time answer (classic <DateTime>) serialized as a `datetime` result. |
| `references/rating-control.md` | `interfacesComponentsEnabled: true` | Star / Likert / numeric rating (classic <Rating>) serialized as a `rating` result. |
| `references/pairwise-ranker.md` | `interfacesComponentsEnabled: true` | Side-by-side A/B preference (classic <Pairwise>) serialized as a `pairwise` result. |
| `references/ranker-board.md` | `interfacesComponentsEnabled: true` | Drag-to-rank list and bucket sorting (classic <Ranker> / <List> + <Bucket>) serialized as `ranker`. |
| `references/answer-form.md` | `interfacesComponentsEnabled: true` | Required for multi-question, per-region, per-item, or conditional-gated answers (also works for single task-level questions alongside standalone controls). |
| `references/region-list.md` | `interfacesComponentsEnabled: true` | The shell's Regions panel is the default region list. Add a region / segment list, inspector or search to a Screen only when the user explicitly asks — then build it with RegionList wired to the shell's selection, visibility and delete callbacks; never refuse. |
| `references/image-canvas.md` | `interfacesComponentsEnabled: true` | Image annotation canvas (classic <Image> + Rectangle/Polygon/Ellipse/KeyPoint/Brush/Bitmask/Vector labels and MagicWand) with LS-exact % geometry and cancellable worker serialization for large masks. |
| `references/video-canvas.md` | `interfacesComponentsEnabled: true` | VideoVector drawing, video player controls (Play, Pause, Stop, frame navigation), object tracking and activity timelines. |
| `references/scene3d-canvas.md` | `interfacesComponentsEnabled: true` | Extracted 3D scene tools, source workers, pane layouts and a controlled document workspace for temporal, camera, classification and review workflows; full parity acceptance remains in progress. |
| `references/audio-canvas.md` | `interfacesComponentsEnabled: true` | Interactive waveform canvas component, off-main-thread Web Worker audio decoding, and direct controlled region contract. |
| `references/time-series-canvas.md` | `interfacesComponentsEnabled: true` | Multi-channel time series with range/instant labeling (classic <TimeSeries> + <TimeSeriesLabels>). |
| `references/media-transport.md` | `interfacesComponentsEnabled: true` | Classic `sync` groups: one transport and shared playhead for VideoCanvas / AudioCanvas / TimeSeriesCanvas (+ transcripts that follow the audio) via `syncGroup`. |
| `references/text-canvas.md` | `interfacesComponentsEnabled: true` | Span labeling over plain text, HTML, or dialogue / transcript paragraphs (classic <Text>/<HyperText>/<Paragraphs> + <Labels>): resizable spans, symbol/word/sentence/paragraph granularity, virtualized long documents, transcripts synced to audio/video (syncGroup), author filter, shell-drawn relations. |
| `references/document-canvas.md` | `interfacesComponentsEnabled: true` | Multi-page PDF / page-image OCR: boxes (rotatable), polygons, PDF text-layer selection (classic OcrLabels) with text auto-fill, built-in in-browser OCR for page images and scanned PDFs, per-region transcription, thumbnails and custom side-by-side layouts. |
| `references/scenarios.md` | `scenariosEnabled: true` | Browser scenario module contract, tools, locators, execution, and behavioral verification. |

5. Read only the `references/reference.md` sections you need (start with
   **Schemas & sample data** whenever the UI reads `task.data`). Open
   `references/examples.md` only when reference.md sends you there.

## Runtime notes for local authoring

> Run `scripts/resolve-flags.mjs` first and follow the **Active Runtime Notes** it prints for your target Label Studio server's live capabilities.

- **Injected globals.** Beyond the `React` / hooks / `getField` globals listed in
  `core-contract`, the sandbox injects `EditorUI` (the Screen-facing `@humansignal/ui` subset) and
  `EditorDeps` (e.g. `EditorDeps.audioDecoder.WasmStreamingDecoder`, `EditorDeps.video.probeFrameRate`).
- **`window.InterfaceComponents` (capability-gated — resolved by `scripts/resolve-flags.mjs`).**
  Run `scripts/resolve-flags.mjs` first and follow the **Active Runtime Notes** it prints:
  - When `interfacesComponentsEnabled: true`, use `window.InterfaceComponents.*` (never destructure the proxy),
    read `references/components-contract.md` and `references/components-enabled/*.md`, and serialize with the
    component helpers.
  - Only when the target server explicitly reports `interfaces_components: false` (or Interface Components were
    explicitly disabled via `--no-interfaces-components` / `INTERFACE_SKILL_INTERFACES_COMPONENTS=false`) should
    you omit `window.InterfaceComponents` (except the Data Collection surface in `collection-upload` when `collectionEnabled: true`).
  - When the capabilities endpoint is unreachable or unconfigured (`source: "fallback"`), do **not** assume
    Interface Components are off — report the reason so the user can configure `LABEL_STUDIO_URL` and
    `LABEL_STUDIO_API_KEY` locally in their shell environment or `.env` (never ask the user to paste an API key
    in chat or pass keys on the command line) before rerunning `scripts/resolve-flags.mjs`, or confirm and rerun
    with `--capabilities-preset=ic`.
- **`EditorUI` two-path trap.** `EditorUI` is injected only inside the runtime iframe, **not** in the
  admin-time eval that extracts `paramsSchema`. A top-level `EditorUI` reference throws
  `EditorUI is not defined` and silently breaks `paramsSchema` in Labeling Settings. Reference it inside
  render only (`EditorUI.Typography`, `EditorUI.Button` at the point of use) and never destructure it, or omit it
  and use inline styles with design tokens.
- **Shell-owned behavior.** The labeling shell owns Submit/Update, undo/redo/reset, the Regions/Info/Relations
  panels, region visibility, and comments. Drive them through the props and callbacks in `core-contract` and
  `spatial-bounding` (`addRegion`, `updateRegion`, `deleteRegion`, `selectRegion`, `selectedRegionIds`,
  hidden/locked state). Do not re-implement them in the screen: a custom Delete button, local-only region state,
  or ignoring hidden state breaks the shell's panels and history. Hand-rolled polygons and closable polylines must
  also call `announceIncompleteRegion` and `subscribeDraftHistory` from `spatial-bounding` while drawing so the
  Regions and History tabs, Undo/Redo, and Submit gate stay in sync before the shape is closed. For image screens, keep panning bounded inside the canvas/viewport boundaries (use `ImageCanvas` when Interface Components are enabled, or bounded `panView(v, dx, dy, viewportRef.current, fitted.width, fitted.height)` from `spatial-bounding` on custom viewports — never add raw pointer deltas directly to pan coordinates).
- **Compiler extraction.** The compiler turns the last parenthesized object literal into the module export. If the
  file does not end with a bare `({ default: ... })`, the editor rejects it with
  *"Module missing 'default' function export."*
- **No persistent storage.** `localStorage` / `sessionStorage` are in-memory shims that reset on every iframe
  remount; persist only through the mutation callbacks and annotation results.
- **Links.** `<a href="https://...">` clicks and `window.open(url)` open in a new browser tab through the host
  (https and `/` app paths only, never `http://`; `window.open` returns `null`), and only during a real click:
  call `window.open` in the handler before any `await`. External pages cannot be shown in an `<iframe>` inside
  the screen (it inherits the sandbox: no origin, popups or PDF plugin), so link to them, or render task files
  with `DocumentCanvas` / `ImageCanvas` / `AudioCanvas` / `VideoCanvas` when Interface Components are enabled (or yourself with pdf.js on a canvas, `<img>`, `<video>` in Flag-OFF mode). Google Docs deep-links only to headings
  (`#heading=h.…`) and bookmarks (`#bookmark=id.…`).
- **Sample data.** Keep `task.json` compact and use the exact `default` task-data paths for every required
  `dataField` in `inputSchema` / `paramsSchema` (plus representative `optional: true` fields where helpful). `task.json` must be the raw `task.data` object (top-level keys
  like `"prompt"`, `"images"`), never wrapped in `{ "data": ... }`.
- **Saving to Label Studio (only when the user asks).** Keep authoring and validation local by default; do not
  upload, sync, or publish to a Label Studio server unless the user explicitly asks to save the interface. When
  the user asks to save to their Label Studio workspace, use
  `label-studio-sdk interface sync <dir> --title "<Title>"` (new interface; add `--workspace <id>` when
  requested) or `label-studio-sdk interface sync <dir> --message "<change>"` (existing interface, tracked by
  the sidecar file) — use `--dry-run` first to preview without writing. `sync` saves an **unpublished draft**
  by default so the user can review and publish it in Label Studio; do **not** pass `--publish` unless the user
  explicitly confirms they want to publish a version for new projects. `sync` extracts `inputSchema` /
  `outputSchema` / `paramsSchema` from the module and stores them with the code. **Never** `POST` / `PATCH`
  `/api/interfaces/` yourself: the server cannot read the schemas from the code, so a hand-built request saves
  an empty `output_schema` / `input_schema` without any error, and projects created from the interface lose
  their Data Manager annotation filters. After a user-requested sync, confirm the saved interface returns a
  non-empty `output_schema` (e.g. via `GET /api/interfaces/<id>/`).
