# site/AGENTS.md

The Rundown marketing site: an Astro site whose homepage is an interactive demo
that runs the real CLI in the browser through WebContainer.

## Verifying a site change

Two tiers, catching different things:

- **`pnpm run check:types:site`** (`astro check`, ~5s) runs inside `pnpm run verify`; run it on every edit. The site tsconfig adds `exactOptionalPropertyTypes` to `astro/tsconfigs/strict`: without it `{ recursive: someOptionalBoolean }` is assignable to `{ recursive?: boolean }`, which is how an explicit `undefined` reached WebContainer's `fs.rm` (it rejects one at runtime) and shipped.
- **`pnpm run verify:site`** (minutes) builds the snapshot and runs Playwright, the only end-to-end check of the demo. Run it whenever you touch `site/src`, and run Playwright only through it: it builds the snapshot and manages the Astro server. When it reports reusing a server on port 4321, confirm that server belongs to this worktree or stop it first, or you test another checkout's code.

Biome, cspell and Prettier all exclude `site/`, so formatting and spelling here are unchecked. Match the surrounding file by hand; a formatter run reformats the whole tree.

## WebContainer

- **The snapshot is built, not committed.** `public/rundown-snapshot.bin` holds the pre-built CLI and must exist before `astro dev` or Playwright will work: `pnpm --filter site run build:snapshot`. CI builds it. Its size budget and pruning: [architecture.md § Site snapshot](../docs/internal/architecture.md#site-snapshot-size-budget-and-pruning).
- **Nested `rundown` commands run in-process.** WebContainer's nested `spawn` loses stdio, so `packages/cli/src/services/internal-commands.ts` intercepts the commands it supports and falls back to spawn for the rest: [architecture.md § WebContainer Environment](../docs/internal/architecture.md#webcontainer-environment).

## `.rundown/` paths are a checked mirror

The site runs in a browser, so it cannot import `packages/core/src/paths.ts` (a Node module). `src/lib/rundown-paths.ts` copies every `.rundown/` path the site touches, and `src/lib/rundown-paths.parity.ts` asserts each copy type-equal to core's, so a rename in core fails `astro check` naming the drifted constant. The `-wal`/`-shm` sidecars mirror core's `DB_SIDECAR_SUFFIXES` the same way, and `DB_FILES` derives from that tuple: delete no sidecar by hand, or the demo boots on the previous run's WAL.

**Keep every constant in `rundown-paths.ts` on its inferred literal type.** The parity check compares literal types; its `IsLiteral` conjunct makes widening either side (`: string`, `: readonly string[]`) a type error, because `Same<string, string>` would otherwise hold for any two values and leave the check green while disarmed.

## Scenario placeholders

Scenario commands name their authority as `--token ${TOKEN}` (and `${RUN_ID}` for selectors), values that exist only once that scenario's `rundown run` has printed them. `src/lib/scenario-placeholders.ts` captures them from each command's output (the `runbook_started` JSON event, or the `Owner token:` / `Run:` lines under `--text`) and substitutes them into later commands, mirroring `CAPTURE_PLACEHOLDERS` in `packages/cli/src/helpers/command-sequence.ts`. The terminal echoes the command as written; only the executed argv carries the token.
