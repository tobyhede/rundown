# Rundown

Rundown runs executable runbooks written in Markdown. `@rundown-org/core` holds
the XState state machine, `parser` feeds it, and `cli`, `mcp` and
`claude-code-plugin` are thin front ends onto it.

## Architecture

- **The core state machine owns all runbook behaviour**: step transitions,
  result aggregation, action dispatch, lifecycle. Front ends dispatch into core
  APIs and render the events, diagnostics and exit codes that come back. When a
  behaviour can't be expressed in the machine, extend the machine. Runbook logic
  found in a front end is debt: move it into core.
- **Trade-offs resolve in this order: correctness, type safety, clean seams,
  test coverage.** When the correct fix is bigger than the shortcut (an `any`, a
  skipped test), make the correct fix or raise the design question.
- **Writing guards or dispatch in core**: discriminated unions drive dispatch,
  never raw action-type string checks; every action propagates as itself (_no
  silent mapping_); state IDs come from the XState graph. Read
  [§ Design Principles](docs/internal/architecture.md#design-principles).
- **Adding a side effect or actor to step execution**: classify it and wire its
  inputs per
  [§ Side-effect categorisation](docs/internal/architecture.md#side-effect-categorisation)
  and [§ Actor input wiring](docs/internal/architecture.md#actor-input-wiring).
  Persisted machine context holds only data.
- **Changing run-state writes or file locks**: read
  [concurrency.md](docs/internal/concurrency.md) first. Run state has one writer
  ([ADR 0005](docs/adr/0005-one-writer-per-run.md)): the Owner Token authorizes
  every write; each write is one conditional save on `state_version`, and a
  conflicting write surfaces as `CONCURRENT_MODIFICATION`, refused and never
  retried. A change that seems to need a lock, retry loop, fence or grant is a
  design question for the user.

## Active development

Nothing exists outside this repo: no release, no users, no data or consumers
elsewhere. Seeds, fixtures and scripts in the repo generate everything
development and testing need, and any inconsistency in that state is a bug to
fix, never a compatibility case to preserve. A fresh clone bootstraps, and a
hard reset to it is one command; a slow or manual reset is a bug. Two rules
follow.

### State Persistence

**Persisted run state: reject, never migrate.** When a state field, XState state
ID, snapshot context, variable layout or `runs` column changes, update the
current model and let older rows _fail closed_: the CLI detects invalid state
(version gate or structural guard) and prompts the user to finish or prune.
Recovery is always the user's explicit finish, stop, prune or restart; no code
reads, adapts or rewrites an older row (no migration, fallback parser,
legacy-field hydration or shim).

Two hand-bumped gates guard it: `CURRENT_SCHEMA_VERSION`
(`packages/core/src/runbook/persisted-state-guards.ts`, run state and snapshot)
and `SCHEMA_VERSION` (`packages/core/src/runbook/storage/schema.ts`, the SQLite
DDL). Their TSDoc says when each moves. A red `persisted-state-shape.test.ts` is
the prompt to decide on `CURRENT_SCHEMA_VERSION`; a DDL edit moves
`SCHEMA_VERSION`. A fixture's `schemaVersion` names a constant, never a number:
`CURRENT_SCHEMA_VERSION` for readable state, `FOREIGN_SCHEMA_VERSION`
(`core/testing/run-fixtures`) for refused state.

### Changesets

A changeset is the release note: get the _what changed and why_ prose right, and
pick any bump. Semver and hypothetical-consumer breakage are never review
findings; rank findings by their effect on this repo's behaviour, tests or
readability.

## Working in the repo

- **Run `pnpm run verify` before every push.** It is the only gate that runs
  cspell and typed ESLint.
- **Format TS/JS/JSON/CSS with Biome**
  (`npx biome check --config-path=. --write <files>`). Prettier is
  Markdown-only: Biome cannot undo a Prettier pass over TypeScript.
- **Touching `site/`**: also run `pnpm run verify:site`, and read
  [site/AGENTS.md](site/AGENTS.md).
- **Writing tests**: read [testing.md](docs/internal/testing.md) (core-service
  doubles, JSON-first CLI assertions).
- **Mutation testing**: start from `pnpm run test:mutate:changed` and read
  [mutation-testing.md](docs/internal/mutation-testing.md).
- **Adding a CLI command**: dispatch into a core API and emit through
  `OutputEmitter`; see
  [cli.md § Output Format](docs/reference/cli.md#output-format).
- **Adding or bumping a GitHub Action**: pin it by commit SHA with a version
  comment (`@<sha> # v6`).
- **Write `rundown`, never `rd`**, in docs, skills and runtime strings:
  oh-my-zsh's `alias rd=rmdir` shadows the `rd` bin.
- **JSON is the agent format.** Every command emits JSON by default; `--text` is
  for humans, so leave it out of agent-driven commands and guidance.
- **Driving a run**: follow the `running-runbooks` skill. Commands, flags and
  runbook discovery: [cli.md](docs/reference/cli.md). Output schemas:
  [cli-output.md](docs/spec/cli-output.md). Policy:
  [security.md](docs/reference/security.md). Templates and variables:
  [language.md §9–10](docs/spec/language.md#9-templating). `FOR` data sources:
  [runtime.md §6](docs/reference/runtime.md#6-data-sources).

## Domain language

**Result → handler → action.** A step yields a _result_ (`pass`/`fail`); its
_handler_ (`PASS CONTINUE`, `FAIL RETRY 2 STOP`) maps the result to an _action_
(`CONTINUE`, `NEXT`, `BREAK`, `DEFER`, `RETRY`, `STOP`, `COMPLETE`, `GOTO`).
Name each layer by its own term.

## Agent skills

- **Filing, reading or organizing issues** (including epic/cluster/leaf
  roadmaps): [issue-tracker.md](docs/agents/issue-tracker.md).
- **Labelling an issue or running triage**:
  [triage-labels.md](docs/agents/triage-labels.md).
- **Before exploring an area or naming a domain concept**: read `CONTEXT-MAP.md`
  and the relevant ADRs ([domain.md](docs/agents/domain.md)).

**Witness rule.** Open an issue only with a witness: a failing test that pins
the defect (committed or on a named branch, and linked from the issue), or the
decision a design question blocks on. Without one, tell the user in the
conversation or comment on the existing issue.

## Documentation

Index: [docs/README.md](docs/README.md). Route each doc by **descriptive**
versus **prospective**:

- Current design and implementation → `docs/internal/`, edited in place.
- Planned work → `docs/superpowers/` as a dated (`YYYY-MM-DD-…`), write-once
  spec, plan or note; a revised design is a new file.
- Roadmaps and follow-up work → GitHub issues.

`scenarios:` frontmatter is internal test and demo tooling and stays out of
`docs/spec/`; see [scenarios.md](docs/internal/scenarios.md).
