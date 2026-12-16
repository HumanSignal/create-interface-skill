<!-- GENERATED from HumanSignal hs-platform services/lse/web/libs/interface-skills (FIT-2953). Do not edit here; edit the source modules — CI republishes on merge. -->

# Input / output schemas (Core)

### Cross-schema dataField contract (REQUIRED)

`paramsSchema`, `inputSchema`, and `sample_data` form one contract for each task-data column the interface reads:

| Schema | Stores | Example for pin IDs |
|---|---|---|
| `paramsSchema` | Column **name** in `props.params.*Field` | `"pin_id"` (string path) |
| `inputSchema` | Column **value type** (`dataType`) and optionality (`optional: true`) | `"number"` (CSV imports numeric IDs as ints) |
| `sample_data` | Example values matching `dataType` | `316659417561986437` |

Rules:
- **Same keys** — e.g. `idField` in both `paramsSchema` and `inputSchema` (not raw `pin_id` in one schema and `idField` in the other).
- **Same default path** — both schemas point at the same `task.data` key (e.g. `"pin_id"`).
- **Field mapping in `paramsSchema`** — use `type: "dataField"` (preferred) or legacy `type: "string"` for `*Field` remapping params. These store a column name/path, **never** a value type. Do **not** use `type: "int"`/`"number"`/`"integer"` on field-mapping params.
- **Value type and optionality in `inputSchema`** — every `dataField` must declare explicit `dataType`: `"string"`, `"number"`, `"array"`, or `"object"`. Numeric ID columns (pin IDs, user IDs, SKUs) → `dataType: "number"`. Mark any task field the screen works without using `optional: true` on its `inputSchema` entry (import validation reads `optional: true` from `inputSchema` only; never use `required: false` on a `dataField`).
- **`sample_data` matches `dataType`** — strings for `"string"`, numbers for `"number"`, arrays for `"array"`.

Other `paramsSchema` properties (labels, booleans, numeric thresholds) keep their natural JSON Schema types — the rules above apply only to **field-mapping params** (`*Field`).

```js
// paramsSchema — column name remapping (stores a path, not a value type)
idField: {
  type: "dataField",
  default: "pin_id",
  description: "Task data field with the pin identifier",
},

// inputSchema — actual task-data value type (mirrors paramsSchema key)
idField: {
  type: "dataField",
  dataType: "number",
  default: "pin_id",
  description: "Pinterest pin identifier",
},
```

### inputSchema (REQUIRED)

Declares which task data fields the interface reads from. This tells the system what data shape is needed for import validation and field mapping in the Prompter. Each property uses `type: "dataField"` with a `default` path into the task data.

```js
inputSchema: {
  type: "object",
  properties: {
    textField: {
      type: "dataField",
      dataType: "string",
      default: "text",
      description: "Task data field containing the text to classify",
    },
    imageListField: {
      type: "dataField",
      dataType: "array",
      default: "images",
      optional: true,
      description: "Optional list of attached image URLs in task.data",
    },
  },
},
```

Rules:
- Mirror the `dataField` entries from your `paramsSchema` — same keys, same defaults
- Each property represents one task data field the interface reads (e.g. text, image, audio)
- Set `dataType` to `"string"`, `"number"`, `"array"`, or `"object"` (required). Lists of URLs/options/images MUST use `dataType: "array"`. Numeric ID columns MUST use `dataType: "number"` (CSV import auto-types numeric columns as integers).
- **Required vs. optional `dataField`s:** Every `dataField` is **required** at task import unless its `inputSchema` entry declares `optional: true`. Never write `required: false` on a `dataField` (import validation ignores it, and `inputSchema.required` does not control `dataField` optionality). Keep the **primary content** being labeled required so raw single-file uploads auto-map onto it and empty tasks fail import. Add `optional: true` on `inputSchema` for supplementary metadata, mode-specific fields, and any input the screen renders only when present (absent optional fields pass import; present ones are still type-checked).
- **Variable counts / "up to N" inputs:** Prefer a single `dataType: "array"` `dataField` (e.g. `videosField` with `default: "videos"`; add `optional: true` if tasks may omit the key) when designing a new task shape for 0..N items. When matching an existing flat / tabular dataset with fixed numbered slots (e.g. `video_url_0`…`video_url_3`, `audio_url_0`…`audio_url_3`), mark every slot that a task may omit with `optional: true` in `inputSchema` and render each slot only when it has data.
- **Alternative inputs ("this field or that one"):** When a task must supply one of several inputs (a document URL **or** page image URLs, a table **or** plain text), mark each with `optional: true` **and** the same `requiredGroup: "<name>"` on its `inputSchema` entry. A task with none of the group's fields holding a value (null, blank text and empty lists do not count) then fails import and the project's compatibility check, instead of importing and rendering an empty screen. Use a group only for real alternatives; a field the screen always needs stays required.
- The `default` value is the expected key in `task.data` (e.g. "text" means `task.data.text`)
- Include a `description` explaining what data this field should contain
- `sample_data` / INPUT EXAMPLE keys MUST use those `default` task paths — never alternate names like `image1` when the dataField default is `Images` or `images`. Provide values for every required `dataField`, plus representative optional fields where helpful for the preview.
- For a single array dataField, put values in one array at the declared path (e.g. `Images: [url1, url2]`), not as separate top-level keys

### outputSchema (REQUIRED)

Declares the annotation output fields this interface produces. This is critical for the Prompter (auto-labeling with LLMs) — without it, the Prompter cannot generate predictions for this interface.

**How it works end-to-end**: The Prompter reads outputSchema to know what structured fields the LLM should return. The LLM returns a JSON object whose keys match the property names in outputSchema. The system then converts those values into Label Studio annotation results (with `from_name` = the property key). Finally, `parseResults` loads those annotations back into the UI as regions.

**Key rule**: Each property key in outputSchema must match the `from_name` used in your `getResults` and `parseResults` functions. Choose meaningful names based on what the interface annotates (e.g. "category", "severity", "explanation") — not hardcoded to any specific domain.

The schema is a JSON Schema object. Use `$param` to reference a paramsSchema key so enum values stay in sync with configurable labels.

**Fields are optional by default (FIT-3078)**: classic parity — a classic `<TextArea>`, `<Choices>` or `<Rating>` is optional unless `required="true"`, so an annotator can submit an empty annotation. Add a field to `outputSchema.required` (and show a required marker) only when the user asks for it to be required / mandatory; a caption, description or comment box is optional unless the user says otherwise.

**Required fields**: Any control marked required in the UI (textarea, choices, keypoints the user must place, etc.) MUST appear in `outputSchema.required`. Preview and submit/update validate against that list — a UI-only asterisk is not enough. Draft autosave does not block on outputSchema (partial work-in-progress is allowed).

```js
outputSchema: {
  type: "object",
  required: ["sentiment"],
  properties: {
    // Single-choice classification (from_name must match getResults/parseResults)
    sentiment: {
      type: "string",
      title: "Sentiment",
      description: "The sentiment classification",
      enum: DEFAULT_LABELS.map((l) => l.name), // same top-level constant as paramsSchema.labels.default
      "$param": "labels",   // at runtime, enum is replaced with names from paramsSchema.labels
    },
  },
},
```

Field type patterns:

| Annotation type | JSON Schema type | Extra fields | LLM returns |
|---|---|---|---|
| Single-choice (radio/select) | `"string"` | `enum: [...], "$param": "labels"` | `"Positive"` |
| Multi-choice (checkboxes) | `"array"` | `items: { type: "string", enum: [...], "$param": "labels" }` | `["A", "B"]` |
| Multi-select image URLs / string lists | `"array"` | `items: { type: "string" }` (no `enum` on items) | `["url1", "url2"]` |
| Free text (textarea) | `"string"` | none (omit the `textarea` result when the trimmed text is empty — never emit `text: [""]`) | `"some text"` |
| Date / time | `"string"` | `format: "date-time"` (or `"date"` / `"time"`) | `"2024-05-01T10:15:30"` |
| Several dates / times | `"array"` | `items: { type: "string", format: "date-time" }` | `["2024-05-01T10:15:30", ...]` |
| Boolean (yes/no) | `"boolean"` | none | `true` |
| Number (rating/score) | `"number"` or `"integer"` | optional `minimum`/`maximum` | `4` |
| Spatial marks / Spans | `"array"` | `items: { type: "string", enum: [...] }` | category strings only; coordinates/spans come from annotator UI |

Rules:
- Every annotation output field must have a corresponding property
- Property keys must match the `from_name` values in `getResults` and `parseResults`
- Per-region follow-up answers must NOT use an undeclared sibling `from_name` (e.g. `"followUp"`). Put them on the parent field via `items.properties.answers` (or declare a real top-level outputSchema property). Emitting undeclared `from_name`s fails preview/submit validation (FIT-1979).
- Date / time answers emit the classic DateTime result: `{ from_name, to_name, type: "datetime", value: { datetime: "2024-05-01T10:15:30" } }` — one result per entry for an array field. Declare the field with a date/time `format` as above; a `textarea` result on it also validates, but any other type (or `value.text` on a `datetime` result) fails submit (FIT-3069).
- Use `$param` to link to a labels/choices param — put it directly on the field for single-choice, or on `items` for multi-choice arrays
- Always provide `enum` alongside `$param`, derived from the constant that holds the default labels (`enum: DEFAULT_LABELS.map((l) => l.name)`), never a second literal copy of the list; the values get overridden at runtime
- Include `title` and `description` for each property — these help the LLM understand what to produce

#### Conditional fields with `dependsOn`

Use `dependsOn` when a field should only be filled based on another field's value. The Prompter tells the LLM to set the field to null when the condition doesn't match.

Saving an annotation or prediction refuses an answer to such a field when its parent is answered with a value that doesn't trigger it (per region for per-region answers), so `getResults` must leave those answers out.

Structure:
```js
outputSchema: {
  type: "object",
  required: ["category"],
  properties: {
    category: {
      type: "string",
      title: "Category",
      description: "Primary defect category",
      enum: ["Hardware", "Software", "None"],
      "$param": "categories",
    },
    hardware_subType: {
      type: "string",
      title: "Hardware Issue Type",
      description: "Specific hardware problem",
      enum: ["Screen", "Battery", "Button"],
      "$param": "hwLabels",
      dependsOn: {
        field: "category",
        paramKey: "hardware",
      },
    },
  },
}
```

Rules for conditional fields:
- Top-level fields go in `required` array; conditional fields MUST NOT be in `required` (they only apply when condition is met)
- Use a meaningful key name that indicates parent context (e.g. `hardware_subType` or `hardwareType`)
- `dependsOn.field` MUST reference another property key in outputSchema
- `dependsOn.paramKey` MUST match the `key` of the parent label that triggers the child; use an array for multiple triggers
- When the child shows once ANY parent option is picked (whatever options the project configures), use `dependsOn: { field: "category", any: true }` instead of `paramKey`
- Every follow-up question MUST declare `dependsOn` on its parent: when the follow-up has low agreement, a partial annotation asks it together with its parent only if `dependsOn` links them
- In `paramsSchema`, parent labels MUST include stable `key` properties so child controls know which parent value triggers them
- In `getResults`, return an AnnotationResult for each active conditional field that has a selected value
- In `parseResults`, ignore null/empty conditional values — do not convert them to regions

### parseResults (REQUIRED)

`parseResults` is the inverse of `getResults`: it receives an array of stored AnnotationResult objects and reconstructs UI state (`{ regions, relations }`).

Key rules:
- Handle empty or missing inputs gracefully (`results || []`)
- Extract `from_name` to match regions to output fields
- Convert result `value` objects back into UI region shapes with `id`, `type`, `labels`, `colors`
- Restore `colors` from `props.params.labels` (match by name) so custom label colors persist after submit/reload
- Separate relations (`r.type === "relation"`) from region results and reconstruct relation nodes/labels
- Return `{ regions, relations }` object

### Optional module slots

The trailing object literal returned by the module function can include optional slots:
- `default`: The main React screen component (REQUIRED)
- `paramsSchema`: UI configuration schema for settings panel
- `inputSchema`: Data import field mapping schema (REQUIRED)
- `outputSchema`: Annotation export field mapping schema (REQUIRED)
- `getResults(regions, relations)`: Converts UI regions to AnnotationResult array (REQUIRED)
- `parseResults(results)`: Converts AnnotationResult array to UI regions (REQUIRED)
