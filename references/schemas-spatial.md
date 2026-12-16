<!-- GENERATED from HumanSignal hs-platform services/lse/web/libs/interface-skills (FIT-2953). Do not edit here; edit the source modules — CI republishes on merge. -->

# Spatial / Image / PDF schemas

#### Multi-select image URLs (array of strings, NOT enum labels)

When the annotator picks one or more **image URLs** (or other plain strings) from task data — not named category labels — use an **array of strings without `items.enum`**. This is different from multi-checkbox **categories** (which use `items.enum`).

```js
// outputSchema
selected_images: {
  type: "array",
  title: "Selected images",
  description: "URLs of images the annotator selected",
  items: { type: "string" },
},

// getResults — MUST match platform pass-through (type labels, bare array on value)
getResults(regions, relations) {
  const regionResults = (regions || [])
    .filter((r) => r.type === "selected_images")
    .map((r) => ({
      id: r.id,
      from_name: "selected_images",
      to_name: "images",           // match your input dataField default
      type: "labels",
      value: r.labels ?? r.urls ?? [],   // bare array — NOT { choices: [...] }
      origin: "manual",
    }));
  const relationResults = (relations || [])
    .filter((rel) => rel.node1Id && rel.node2Id)
    .map((rel) => ({
      id: rel.id,
      from_name: "",
      to_name: "",
      type: "relation",
      value: {},
      from_id: rel.node1Id,
      to_id: rel.node2Id,
      direction: rel.direction,
      labels: rel.labels || [],
    }));
  return [...regionResults, ...relationResults];
},

// parseResults
parseResults(results) {
  const regions = (results || [])
    .filter((r) => r.type !== "relation" && r.from_name === "selected_images")
    .map((r) => {
      const picked = Array.isArray(r.value)
        ? r.value
        : (r.value?.labels ?? r.value?.choices ?? []);
      return {
        id: r.id,
        type: "selected_images",
        labels: picked,
        colors: [],
        score: null,
        hidden: false,
        locked: false,
        selected: false,
        parentId: null,
        text: picked[0] ?? "",
      };
    });
  const relationResults = (results || []).filter((r) => r.type === "relation");
  const regionMap = {};
  for (const reg of regions) regionMap[reg.id] = reg;
  const relations = relationResults.map((rel) => {
    const node1 = regionMap[rel.from_id];
    const node2 = regionMap[rel.to_id];
    return {
      id: rel.id,
      direction: rel.direction || "right",
      visible: true,
      labels: rel.labels || null,
      node1Label: node1?.labels[0] || node1?.type || rel.from_id,
      node2Label: node2?.labels[0] || node2?.type || rel.to_id,
      node1Id: rel.from_id,
      node2Id: rel.to_id,
    };
  });
  return { regions, relations };
},
```

Do **not** use `type: "choices"` with `value: { choices: [...] }` for this pattern — that is for `items.enum` multi-checkbox categories only.

#### Spatial per region — keypoints / image marks (`array` + `items.enum`)

Use the **spatial per region** row when the annotator places **keypoints, clicks, or boxes** on an image and each mark has a category from `items.enum`. outputSchema is still `type: "array"` + `items: { type: "string", enum: [...] }`, but `getResults` emits **one AnnotationResult per mark** with an object `value` containing numeric coordinates and the label key.

```js
getResults(regions, relations) {
  const regionResults = (regions || [])
    .filter((r) => r._hasCoords !== false)
    .map((region) => ({
      id: region.id,
      from_name: "keypoints",
      to_name: "image",
      type: "keypointlabels",
      value: {
        x: Number(region._x),
        y: Number(region._y),
        width: region._width ?? 1,
        keypointlabels: region.labels || [],
      },
      origin: "manual",
    }));
  const relationResults = (relations || [])
    .filter((rel) => rel.node1Id && rel.node2Id)
    .map((rel) => ({
      id: rel.id,
      from_name: "",
      to_name: "",
      type: "relation",
      value: {},
      from_id: rel.node1Id,
      to_id: rel.node2Id,
      direction: rel.direction,
      labels: rel.labels || [],
    }));
  return [...regionResults, ...relationResults];
},
```

`parseResults` must handle **two input shapes** for the same `from_name`:

1. **Prompter / prediction load** — `type: "choices"`, `value: { choices: [...] }` (backend always emits this for `array + items.enum`). Expand each label to a shell region with `_hasCoords: false`. **Never throw** on `choices` when Prompter is in scope.
2. **Human save reload** — `type: "keypointlabels"` with object `value` containing numeric `x`/`y`. Copy to `_x`/`_y`, set `_hasCoords: true`. Throw only on malformed coordinates on this path.

**Anti-patterns (will fail save validation or break Prompter at runtime):**
- Strict `throw` on `type === "choices"` while keeping `items.enum` — real Prompter predictions use `choices`.
- Returning `{ regions: [] }` for choices — silent prediction loss; `validateOutputSchemaConsistency` fails on 0 regions.
- Removing `items.enum` to bypass validation — Prompter still sends a non-keypoint shape; LLM loses enum constraint.

Keep `.filter((r) => r._hasCoords !== false)` in `getResults` so unplaced Prompter labels are not serialized until the user clicks.

Example `parseResults` (Prompter categories + placed keypoints):

```js
parseResults(results) {
  const regions = [];
  for (const r of results || []) {
    if (r.type === "relation" || r.from_name !== "keypoints") continue;
    if (r.type === "choices") {
      (r.value?.choices ?? []).forEach((label, index) => {
        regions.push({
          id: r.id ? `${r.id}-prompter-${index}` : `prompter-kp-${index}`,
          type: "keypointlabels",
          labels: [String(label)],
          colors: [], score: r.score ?? null,
          hidden: false, locked: false, selected: false, parentId: null,
          text: String(label),
          _width: 1,
          _hasCoords: false,
        });
      });
      continue;
    }
    if (r.type === "keypointlabels") {
      const value = r.value;
      if (!value || typeof value !== "object") throw new Error("keypoints value must be an object");
      const x = Number(value.x);
      const y = Number(value.y);
      if (!Number.isFinite(x) || !Number.isFinite(y)) throw new Error("invalid x/y");
      regions.push({
        id: r.id, type: "keypointlabels",
        labels: value.keypointlabels ?? value.labels ?? [],
        colors: [], score: r.score ?? null,
        hidden: false, locked: false, selected: false, parentId: null,
        text: (value.keypointlabels ?? value.labels ?? [])[0] ?? "",
        _x: x, _y: y, _width: value.width ?? 1, _hasCoords: true,
      });
    }
  }
  const relationResults = (results || []).filter((r) => r.type === "relation");
  const regionMap = {};
  for (const reg of regions) regionMap[reg.id] = reg;
  const relations = relationResults.map((rel) => {
    const node1 = regionMap[rel.from_id];
    const node2 = regionMap[rel.to_id];
    return {
      id: rel.id,
      direction: rel.direction || "right",
      visible: true,
      labels: rel.labels || null,
      node1Label: node1?.labels[0] || node1?.type || rel.from_id,
      node2Label: node2?.labels[0] || node2?.type || rel.to_id,
      node1Id: rel.from_id,
      node2Id: rel.to_id,
    };
  });
  return { regions, relations };
},
```

Prompter/LLM JSON uses plain arrays like `{ keypoints: ["red", "blue"] }` for **categories only** — coordinates come from the human click workflow.

#### PDF OCR / bounding boxes (`array` + `items.enum` + `rectanglelabels`)

Use this pattern when the annotator draws **bounding boxes on a PDF or document** (OCR region labeling). Same dual-shape `parseResults` contract as keypoints, but serialize with `type: "rectanglelabels"` and `value: { x, y, width, height, rectanglelabels: [...] }` (optional `text` for transcription).

Sample task data: use `/static/interface-agent-assets/nara-written-document-analysis.pdf` on a `document` or `pdf` dataField.

```js
getResults(regions, relations) {
  const regionResults = (regions || [])
    .filter((r) => r._hasCoords !== false)
    .map((region) => ({
      id: region.id,
      from_name: "regions",
      to_name: "document",
      type: "rectanglelabels",
      value: {
        x: Number(region._x),
        y: Number(region._y),
        width: Number(region._width),
        height: Number(region._height),
        rectanglelabels: region.labels || [],
        text: region.text || "",
      },
      origin: "manual",
    }));
  const relationResults = (relations || [])
    .filter((rel) => rel.node1Id && rel.node2Id)
    .map((rel) => ({
      id: rel.id,
      from_name: "",
      to_name: "",
      type: "relation",
      value: {},
      from_id: rel.node1Id,
      to_id: rel.node2Id,
      direction: rel.direction,
      labels: rel.labels || [],
    }));
  return [...regionResults, ...relationResults];
},

parseResults(results) {
  const regions = [];
  for (const r of results || []) {
    if (r.type === "relation" || r.from_name !== "regions") continue;
    if (r.type === "choices") {
      (r.value?.choices ?? []).forEach((label, index) => {
        regions.push({
          id: r.id ? `${r.id}-prompter-${index}` : `prompter-box-${index}`,
          type: "rectanglelabels",
          labels: [String(label)],
          colors: [], score: r.score ?? null,
          hidden: false, locked: false, selected: false, parentId: null,
          text: String(label),
          _hasCoords: false,
        });
      });
      continue;
    }
    if (r.type === "rectanglelabels") {
      const value = r.value;
      if (!value || typeof value !== "object") throw new Error("regions value must be an object");
      const x = Number(value.x);
      const y = Number(value.y);
      const width = Number(value.width);
      const height = Number(value.height);
      if (!Number.isFinite(x) || !Number.isFinite(y) || !Number.isFinite(width) || !Number.isFinite(height)) {
        throw new Error("invalid bbox coordinates");
      }
      regions.push({
        id: r.id, type: "rectanglelabels",
        labels: value.rectanglelabels ?? value.labels ?? [],
        colors: [], score: r.score ?? null,
        hidden: false, locked: false, selected: false, parentId: null,
        text: value.text ?? (value.rectanglelabels ?? [])[0] ?? "",
        _x: x, _y: y, _width: width, _height: height, _hasCoords: true,
      });
    }
  }
  const relationResults = (results || []).filter((r) => r.type === "relation");
  const regionMap = {};
  for (const reg of regions) regionMap[reg.id] = reg;
  const relations = relationResults.map((rel) => {
    const node1 = regionMap[rel.from_id];
    const node2 = regionMap[rel.to_id];
    return {
      id: rel.id,
      direction: rel.direction || "right",
      visible: true,
      labels: rel.labels || null,
      node1Label: node1?.labels[0] || node1?.type || rel.from_id,
      node2Label: node2?.labels[0] || node2?.type || rel.to_id,
      node1Id: rel.from_id,
      node2Id: rel.to_id,
    };
  });
  return { regions, relations };
},
```

UI rules for PDF OCR interfaces:
- Declare every `containerRef` with `useRef(null)` before use in JSX.
- Do **not** use `<embed type="application/pdf">` — the sandbox CSP blocks plugin/object embeds (`default-src 'none'`). Render PDFs with `window.pdfjsLib.getDocument(url).promise`, then `page.render({ canvasContext, viewport })` on a `<canvas>`. `window.pdfjsLib` is preloaded in the sandbox bundle. Same-origin `/static/interface-agent-assets/…` URLs are fetched via the sandbox fetch bridge (pdf.js cannot fetch them directly from the null-origin iframe due to CORS).
- **Avoid position/zoom flicker on annotation tab switches (FIT-4006):** in a hand-rolled `pdfjsLib` viewer, measure the viewport container and apply centered `fitView` inside `React.useLayoutEffect` (not `useEffect`), wait until both viewport and page dimensions are `> 0` before computing fitted size (never clamp an unmeasured `0×0` viewport to a fallback min size like `Math.max(100, width - pad)`), and keep the page container hidden (`visibility: "hidden"`) until centered.
- Resolve root-relative task URLs with `new URL(path, window.__parentUrl)` when `path` starts with `/`.
- **OCR in a hand-written Screen (FIT-3672):** `EditorDeps.documentAI.ocr.recognize(source, { textLayer })` reads the text on a page. `source` is a pdf.js page (its text layer when it has text, else OCR of the rendered page, so scanned pages work too), or an image URL, an `<img>`, a `<canvas>` or an `ImageBitmap`. It resolves to `{ source: "text-layer" | "ocr", width, height, text, words, lines }`; each word (a text run for text-layer text) and line has `text`, `confidence` (null for text-layer text), `x` / `y` / `width` / `height` in % of the page (the region `_x` / `_y` space) and `pixels`. `EditorDeps.documentAI.ocr.textInRect(result, { x, y, width, height })` (% of the unrotated page; or `{ points }`) returns the text under a box by the same rules as DocumentCanvas. OCR runs in a Web Worker (English, a few seconds per page, once per page, cached): start it when the page loads without holding the page render for it, keep the promise, and await it when a box is drawn. Guard with `EditorDeps.documentAI?.ocr` (older hosts lack it). It rejects with `error.code` "unavailable" (no OCR in this browser) or "unreadable" (a cross-origin image whose server sends no CORS headers): leave the text empty for the annotator to type. Never call `window.TextDetector` or `window.Tesseract`, load an OCR script from a CDN, or add a "Run OCR" button: none of them work in the sandbox.

```js
// In the effect that loads the page (a pdf.js page, or the image URL for image tasks):
const ocr = EditorDeps.documentAI?.ocr;
pageTextRef.current = ocr ? ocr.recognize(page).catch(() => null) : Promise.resolve(null);

// When a box is drawn (rect = { x, y, width, height } in % of the unrotated page):
const result = await pageTextRef.current;
const text = result ? EditorDeps.documentAI.ocr.textInRect(result, rect) : "";
props.addRegion({ ...newRegion, text });
```
- Place the bbox overlay `div` absolutely over the canvas (same wrapper) using `_x/_y/_width/_height` percentages (0–100).
- Use `<button type="button">` for label pickers. Guard `props.readOnly` before `addRegion` / `updateRegion`. Skip `region.hidden` in overlay renderers.

#### Brush masks (`brushlabels` — FIT-2898)

When the UI exposes a **Brush** tool (paint stroke / freehand mask / semantic segmentation brush), `getResults` must emit **`type: "brushlabels"`** — never `polygonlabels`.

Full-pixel RLE shape (preferred for true masks):

```js
getResults(regions, relations) {
  const regionResults = (regions || [])
    .filter((r) => r.type === "brush" || r.type === "brushlabels")
    .map((region) => ({
      id: region.id,
      from_name: "masks",
      to_name: "image",
      type: "brushlabels",
      value: {
        format: "rle",
        rle: region._rle || [],
        brushlabels: region.labels || [],
      },
      origin: "manual",
      original_width: region._originalWidth,
      original_height: region._originalHeight,
    }));
  // ...relations as usual
  return regionResults;
}
```

**Commit strokes once (FIT-2942):** paint the in-progress stroke on a local/offscreen canvas while the pointer moves, then encode the mask and call `addRegion` **once** on pointer-up (or `updateRegion` with a **new** `_rle` array / `_imageDataURL` when extending or erasing the selected mask). Never push points into an existing array in place.
- **Never create an empty stub region on pointerdown** (`addRegion` with an empty mask, `_pixelCount: 0`) and fill it later with `updateRegion` — a new region does not exist until the stroke has painted pixels. Start a new region only on pointer-up, and skip `addRegion` when the stroke painted nothing.
- **The region is the source of truth.** Store the committed mask (`_rle` or `_imageDataURL` / `imageDataURL` inside `_value`) and any derived stats (e.g. `_pixelCount`) on the region in that same commit. `getResults` must serialize from region fields only — never from a module-level or ref mask cache, which goes stale on undo/redo, task switches and Node-side validation.
- Release the stroke from the canvas's own `onPointerUp` / `onPointerCancel` (with `setPointerCapture` on pointerdown), not from a `window` listener registered once in `useEffect(..., [])` — that listener closes over the first render's state (**FIT-3090:** a stale `pointerup` leaves only the pointerdown dab as a single-point region).
- **One element owns the whole stroke (FIT-3151).** Put `onPointerDown`, `onPointerMove`, `onPointerUp` and `onPointerCancel` on the **same** element and call `setPointerCapture` on that same element (`event.currentTarget` in its own pointerdown handler). Capturing on a parent (e.g. a pan/zoom viewport `<div>`) while the child `<canvas>` holds move / up retargets every later event to the parent, so the canvas never sees the stroke. If pan or select also needs pointerdown, branch on the active tool inside that one handler instead of splitting the gesture across elements.
- **Never end a stroke on `pointerleave` / `pointerout`.** Pointer capture fires them immediately (and at the image edge), committing only the first dab. End on `pointerup` (or `lostpointercapture`, guarded so it commits once) and discard on `pointercancel`.
- If a screen still calls `addRegion` on pointerdown and again on pointer-up with the same id, the shell **replaces** the region (so the full stroke is kept) rather than dropping the second call or suffixing the id; do not rely on it for new code.

**Hand-rolled brush stroke wiring (FIT-3151)** — copy this shape; it satisfies every rule above. One `<canvas>` owns the gesture, pointerdown only starts local paint, and the region is committed once on release. `toNatural`, `stampLine` (sets `painted`), `mergeMasks`, `maskToRle`, `rleToMask`, `countPixels` and `redrawPreview` are your own helpers.

```jsx
const strokeRef = useRef(null); // { mask, last, painted } only while the pointer is down

const onStrokeDown = (event) => {
  if (props.readOnly || event.button !== 0) return;
  if (tool === "pan") return startPan(event); // other tools branch HERE, not on a parent element
  event.currentTarget.setPointerCapture(event.pointerId); // capture on the element that owns move / up
  const point = toNatural(event);
  strokeRef.current = { mask: new Uint8Array(naturalWidth * naturalHeight), last: point, painted: false };
  stampLine(strokeRef.current, point, point); // local paint only; the region is committed on release
  redrawPreview(strokeRef.current);
};

const onStrokeMove = (event) => {
  const stroke = strokeRef.current;
  if (!stroke) return;
  const point = toNatural(event);
  stampLine(stroke, stroke.last, point);
  stroke.last = point;
  redrawPreview(stroke);
};

const onStrokeUp = () => {
  const stroke = strokeRef.current;
  strokeRef.current = null; // also makes the lostpointercapture call after pointerup a no-op
  redrawPreview(null);
  if (!stroke || !stroke.painted) return;
  // Continue the last region only while it is still editable and carries the active label.
  const target = (props.regions || []).find(
    (r) => r.id === continueRegionId && !r.locked && !r.hidden && (r.labels || [])[0] === activeLabel,
  );
  const mask = target ? mergeMasks(rleToMask(target._rle), stroke.mask) : stroke.mask;
  const patch = { _rle: maskToRle(mask), _pixelCount: countPixels(mask), _originalWidth: naturalWidth, _originalHeight: naturalHeight };
  if (target) {
    props.updateRegion(target.id, patch);
    return;
  }
  const id = crypto.randomUUID();
  props.addRegion({ id, type: "brushlabels", labels: [activeLabel], ...patch });
  setContinueRegionId(id); // "New region" sets this back to null and calls props.selectRegion(null)
  if (props.settings?.selectAfterCreate) props.selectRegion(id);
};

const onStrokeCancel = () => {
  strokeRef.current = null;
  redrawPreview(null);
};

<canvas
  ref={overlayRef}
  onPointerDown={onStrokeDown}
  onPointerMove={onStrokeMove}
  onPointerUp={onStrokeUp}
  onPointerCancel={onStrokeCancel}
  onLostPointerCapture={onStrokeUp}
  style={{ touchAction: "none" }}
/>
```


**Multiple brush / bitmask regions (FIT-3031 — CRITICAL):** each committed region must own an **independent** mask snapshot. Sharing one `_value` object, one `imageDataURL` string you later clear, one `Uint8Array` / `ImageData` buffer, or one module-level "current mask" across regions makes the first row go to `0 px` / vanish from the Regions panel while paint still shows on the canvas.
- On **New region** / starting another object / region: mint a **new** `id`, clear **only** the in-progress stroke canvas, and leave every already-committed region in `props.regions` untouched — never `updateRegion` prior ids with an empty mask, never reset their `_pixelCount`, never reuse the previous region's `id`.
- When calling `addRegion`, pass a **fresh** payload object every time: `{ ...meta, _value: { imageDataURL: offscreen.toDataURL("image/png") } }` or a **copied** `_rle` array (`rle.slice()`). Do **not** keep a module-level `currentValue` / `activeMask` object that the next stroke mutates in place.
- Outliner copy such as `Label · N px` must read `_pixelCount` (or count pixels) from **that** region's own fields at commit time — never from a shared "active mask" counter that the next New region zeroes.
- Hand-rolled bitmask / brush canvases must follow the isolation rules above — never share mask state across regions.

#### Bitmask masks (`bitmasklabels`)

Pixel-wise PNG masks use `type: "bitmasklabels"` with `_value: { imageDataURL: "data:image/png;base64,..." }` (black pixels on a transparent image-sized PNG). The same FIT-2942 commit-once rules and FIT-3031 per-region isolation rules apply — swap `_rle` for a **new** `imageDataURL` string per commit; never share or clear a single data-URL variable across regions.

BBox-style brush masks may use `x`/`y`/`width`/`height` + `brushlabels` instead of RLE. Polygon tools stay on `polygonlabels` + `points` and must not reuse the Brush label.
