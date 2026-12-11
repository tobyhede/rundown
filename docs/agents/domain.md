# Domain Docs

How the engineering skills should consume this repo's domain documentation when
exploring the codebase.

## Before exploring, read these

- **`CONTEXT-MAP.md`** at the repo root — the shared, cross-package language,
  and a pointer to each package's `CONTEXT.md` once one exists.
- **`docs/adr/`** — architectural decisions. Read the ADRs that touch the area
  you're about to work in.

Per-package glossaries (`packages/<package>/CONTEXT.md`) and package-scoped ADRs
(`packages/<package>/docs/adr/`) are created lazily by the `/domain-modeling`
skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) when
terms or decisions actually get resolved. Where one is missing, proceed
silently, without flagging its absence or suggesting it be created.

## File structure

```text
/
├── CONTEXT-MAP.md                      ← shared language
├── docs/adr/                           ← system-wide decisions
└── packages/<package>/
    ├── CONTEXT.md                      ← created when its terms resolve
    └── docs/adr/                       ← created for package-only decisions
```

The five packages are the contexts; their boundaries and the shared terms are in
`CONTEXT-MAP.md`.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal,
a hypothesis, a test name), use the term as defined in `CONTEXT-MAP.md` or the
relevant `CONTEXT.md`. Don't drift to synonyms the glossary explicitly avoids.

`AGENTS.md` already fixes part of this vocabulary and takes precedence over any
`CONTEXT.md` that contradicts it — in particular **Domain language** (result,
handler and action are three distinct layers) and **Architecture**. Treat those
as authoritative glossary entries.

If the concept you need isn't in the glossary yet, that's a signal — either
you're inventing language the project doesn't use (reconsider) or there's a real
gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than
silently overriding. Illustrative shape only — substitute the real ADR:

> _Contradicts `<ADR-ID>` (`<decision>`) — but worth reopening because…_
