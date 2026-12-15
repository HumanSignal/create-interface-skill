<!-- GENERATED from HumanSignal hs-platform services/lse/web/libs/interface-skills (FIT-2953). Do not edit here; edit the source modules — CI republishes on merge. -->

# create-interface-skill

Agent skill for building HumanSignal Interfaces (custom labeling screens for
Label Studio Enterprise) in your own editor or agent.

```bash
npx skills add humansignal/create-interface-skill --skill create-interface-skill -g -a claude-code   # or: -a codex / -a cursor
```

The content is generated from the same skill modules the in-app "Create with
Agent" assistant uses, so local and in-app generation follow identical rules.
When `LABEL_STUDIO_URL` and `LABEL_STUDIO_API_KEY` are configured in your shell environment or `.env`,
`scripts/resolve-flags.mjs` reads them locally and queries `/api/interfaces/authoring-capabilities/`
(falling back to `/feature-flags/` on older releases) so organization capabilities (such as Interface
Components, Data Collection, and Scenarios) match your Label Studio server across flag rollouts and
post-GA archival; when offline or unconfigured, it prints a warning and accepts `--capabilities-preset=ic`
rather than silently assuming Interface Components are off.

## Turning Interface Components ON or OFF at any time

- **Default behavior:** New interfaces follow your Label Studio server's `interfaces_components` capability; existing pre-components interfaces (detected from `*.ls-interface.json` or `Screen.jsx`) stay **OFF** by default so layout, behavior, and annotation output format stay intact.
- **Persistent per-folder toggle (works in Cursor, Claude, Codex across restarts):** add `INTERFACE_SKILL_INTERFACES_COMPONENTS=false` (OFF) or `INTERFACE_SKILL_INTERFACES_COMPONENTS=true` (ON) to the interface directory's `.env` file (or export it in the shell where you launch your agent).
- **One-off toggle in a session:** ask your agent to rerun `scripts/resolve-flags.mjs --no-interfaces-components` (OFF) or `scripts/resolve-flags.mjs --interfaces-components` (ON).

Do not open PRs against this repository; changes are made in hs-platform and
published automatically.
