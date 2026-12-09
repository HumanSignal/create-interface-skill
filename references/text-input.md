<!-- GENERATED from HumanSignal hs-platform services/lse/web/libs/interface-skills (FIT-2953). Do not edit here; edit the source modules — CI republishes on merge. -->

# Interface Components: TextInput

## Interface Components: TextInput

`window.InterfaceComponents.TextInput` replaces classic `<TextArea>`. Props: `value`, `onChange(value)`, `onCommit(value)` (blur / Enter / Cmd+Enter), `commitMode` (auto, blur, enter, mod-enter; single-value mode), `placeholder`, `multiline`, `minRows`, `maxRows`, `minLength`, `maxLength`, `showCharacterCount`, `label`, `regionId`, `readOnly`. Compound members: `TextInput.Counter`, `TextInput.RegionBadge`.

List mode (classic `<TextArea>` with several submissions, `{ text: [...] }`): `multiple`, `values` (controlled list), `onValuesChange(values)` (the full next list after add / edit / delete), `maxSubmissions` (hides the input at the limit), `skipDuplicates`, `editable` (submitted items can be edited and deleted), `showSubmitButton` (default: shown when `rows` > 1), `rows` (1 = input, Enter adds; > 1 = textarea, Shift+Enter / Cmd+Enter / Add button adds). In list mode `onChange` reports the draft and `onCommit` is not called. For entries that must survive a draft save before they are added, use the region-backed pattern in "Several entries" below instead of a local list.

Result: `{ type: "textarea", value: { text: ["..."] } }`. Per-region transcriptions (classic `perRegion`) reuse the **region's id** as the result id and are stored on the region as `_transcription`; emit them as an extra `textarea` result with the same `id` next to the region's own result.

```jsx
function SummaryField(props) {
  const TextInput = window.InterfaceComponents.TextInput;
  const region = (props.regions || []).find((r) => r._fromName === "summary" && r.type === "textarea");
  const [draft, setDraft] = React.useState(region ? (region._value.text || []).join("\n") : "");
  return (
    <TextInput
      label="Summary"
      multiline
      maxLength={500}
      showCharacterCount
      value={draft}
      onChange={setDraft}
      onCommit={(text) => upsertControlRegion(props, { fromName: "summary", toName: "text", type: "textarea", value: { text: text ? [text] : [] } })}
      readOnly={props.readOnly}
    />
  );
}
```
- Commit on `onCommit`, not every keystroke, so undo history stays readable.
- **Minimum length**: when the Screen has a minimum-characters rule (e.g. a `minCharacters` param), pass it as `minLength` to **every** `TextInput` that edits that text — the new-entry composer and each saved entry's editor (or the AnswerForm field's `props`). `TextInput` then shows "Enter at least N characters" while the annotator types and will not add a too-short item in `multiple` mode. Keep the same rule in `getValidationErrors` for submit, but never make it the only feedback: errors computed from saved regions appear only after the entry is added.
  ```jsx
  const min = Math.max(0, Number(props.params?.minCharacters) || 0);
  <TextInput multiline minLength={min || undefined} value={draft} onChange={setDraft} onCommit={save} />
  ```
  Disable an "Add entry" button while `draft.length > 0 && draft.length < min`.
- Use `TextInput` or `AnswerForm` for a single task-level text field; use **`AnswerForm`** for multiple questions, `perRegion`/`perItem` answers, or conditional follow-ups.

### Several entries ("Add entry", classic `<TextArea>` with more than one submission)
Draft autosave, refresh and task switches only keep **regions**. Text that lives only in local state until a button is clicked is lost (FIT-3849). So the empty field for the next entry is never a local-only "composer": it creates its own region on the first keystroke, writes later typing after a short pause / blur / unmount, and "Add entry" only starts a fresh field. Every entry is one `textarea` region with the same `_fromName`. Copy this pattern:

```jsx
const ENTRY_COMMIT_MS = 600;
const newEntryId = () => "response-" + Math.random().toString(36).slice(2, 12);

function ResponseField({ id, region, label, isNext, screenProps }) {
  const TextInput = window.InterfaceComponents.TextInput;
  const locked = !!screenProps.readOnly || !!region?.locked;
  const added = React.useRef(false); // addRegion sent, region not in props yet
  if (region) added.current = false;
  const pending = React.useRef(null);
  const timer = React.useRef(null);
  const write = (text) => {
    const _value = { text: text ? [text] : [] };
    if (!region && !added.current) {
      if (!text) return;
      added.current = true;
      screenProps.addRegion({ id, type: "textarea", labels: [], score: null, hidden: false, locked: false, selected: false, parentId: null, text, _fromName: "responses", _toName: "text", _value });
    } else if (!text && isNext) {
      added.current = false;
      screenProps.deleteRegion(id);
    } else {
      screenProps.updateRegion(id, { text, _value });
    }
  };
  const latest = React.useRef(write);
  latest.current = write;
  const flush = React.useCallback(() => {
    clearTimeout(timer.current);
    if (pending.current === null) return;
    const text = pending.current;
    pending.current = null;
    latest.current(text);
  }, []);
  React.useEffect(() => flush, [flush]); // unmount ("Add entry", task switch): keep what was typed
  return (
    <TextInput
      label={label}
      multiline
      minRows={4}
      maxLength={10000}
      showCharacterCount
      value={(region?._value?.text || []).join("\n")}
      readOnly={locked}
      onChange={(text) => {
        if (locked) return;
        pending.current = text;
        clearTimeout(timer.current);
        if (!region && !added.current) flush(); // first keystroke: the region (and its draft) exists now
        else timer.current = setTimeout(flush, ENTRY_COMMIT_MS);
      }}
      onCommit={(text) => {
        if (locked) return;
        pending.current = text;
        flush();
      }}
    />
  );
}

function ResponsesScreen(props) {
  const entries = (props.regions || []).filter((r) => r._fromName === "responses" && r.type === "textarea");
  const [nextId, setNextId] = React.useState(newEntryId);
  const next = entries.find((r) => r.id === nextId);
  const saved = entries.filter((r) => r.id !== nextId);
  return (
    <section aria-label="Responses" style={{ display: "flex", flexDirection: "column", gap: "var(--spacing-base)" }}>
      {saved.map((region, index) => (
        <ResponseField key={region.id} id={region.id} region={region} label={"Response " + (index + 1)} screenProps={props} />
      ))}
      {!props.readOnly && (
        <ResponseField key={nextId} id={nextId} region={next} isNext label={"Response " + (saved.length + 1)} screenProps={props} />
      )}
      <EditorUI.Button type="button" variant="neutral" look="outlined" size="smaller" disabled={props.readOnly || !next} onClick={() => setNextId(newEntryId())}>
        Add entry
      </EditorUI.Button>
    </section>
  );
}
```
- Never `const [composer, setComposer] = React.useState("")` + `addRegion` inside the "Add entry" click: nothing typed reaches the draft until the click.
- Saved entries load back from `props.regions` (fresh next-entry id per mount), so a reloaded draft shows every typed entry. Removing an entry is `deleteRegion(region.id)`.
