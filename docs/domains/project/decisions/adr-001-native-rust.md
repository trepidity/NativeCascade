---
id: PRJ-ADR-001
type: decision
domain: project
status: proposed
owner: Jared
release_scope: [unresolved]
applies_to: [all]
depends_on: [PRJ-REQ-001]
external_dependencies: []
supersedes: []
superseded_by: []
---
# Use Rust for native execution

## Scope
The language for the native interface runtime.

## Question and Context
Which language should run the compiled interface?

## Decision
Use Rust for native execution.

## Alternatives
| Option | Benefits | Costs or limitations |
| --- | --- | --- |
| Rust | Matches the requested runtime and supports native compilation. | Each operating system needs compatible platform integration. |

## Rationale
The owner specified Rust in the project request.

## Consequences
- Positive: Rust application code can integrate directly with the runtime.
- Negative: Platform support depends on native build targets.
- Follow-up: Compiler output format and rendering libraries remain open.

## Dependencies
PRJ-REQ-001.

## Evidence
Jared, 2026-12-19: "runs native in Rust"

## Open Questions
None.
