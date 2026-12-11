# Testing conventions

Conventions that no linter enforces. Mutation testing, including the rule for
tests that read files outside their own package, is in
[mutation-testing.md](mutation-testing.md).

## Core-service doubles outside `packages/core`

Tests in `packages/core` construct real core services, because core owns that
behaviour. Tests in any other package that mock `@rundown-org/core` pass
object-shaped doubles for injected services:

```typescript
const actorService = { initializeState } as unknown as RunbookActorService;
```

Calling `new core.RunbookActorService(...)` on a mocked module constructs
nothing real. Use an explicit mock constructor only when production code
constructs the service and that construction is what the test is about.

## CLI tests assert the JSON output first

Every command emits JSON by default, and JSON is the contract agents consume.
Assert command contracts on the default JSON path: fields, error envelopes,
schema compatibility, token redaction, and exit codes.

Add `--text` when human-readable rendering is the subject of the test (including
demo and scenario transcripts), or when the output is irrelevant and the test
checks state directly. A non-trivial output change gets separate JSON and
`--text` assertions; text output is never a proxy for the JSON contract.
