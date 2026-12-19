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
# Should the framework be specific to Rust?

## Scope
The relationship between the interface sources and the target language.

## Question and Context
The original request named Rust. The owner subsequently raised the possibility of supporting other languages. Should the framework be specific to Rust?

## Decision
Pending — the owner decides.

## Alternatives
| Option | Benefits | Costs or limitations |
| --- | --- | --- |
| A. Focus on Rust alone | Direct integration with Rust types and tooling | A later target could require changes to the authoring model. |
| B. Keep the interface language independent and explore Rust first | Developers could reuse HTML and CSS across future targets. | The compiler would need to separate interface rules from Rust integration. |
| C. Develop several targets together | Early feedback on portability | Each target adds integration and validation work. |

## Rationale
Consider B to explore portability with one concrete target before investing in several implementations.

## Consequences
The project name and premise can remain language independent. The choice of compiler output, language bindings and target-specific tooling awaits the owner’s decision.

## Dependencies
PRJ-REQ-001.

## Evidence
Question raised by Codex on 2026-12-19 while reviewing the project scope. No decision has been made.
Searched: Rust, language and target across project records and instructions. PRJ-REQ-001 leaves language coverage open.

## Open Questions
The decision above remains open.
