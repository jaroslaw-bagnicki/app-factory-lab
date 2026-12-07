# Decision log

One ADR per stack or design decision, no silent changes. ADR numbers use two digits (01, 02, ...), assigned in authoring order; once assigned, a number is stable.

## Decided

| ADR | Decision | Status |
| --- | --- | --- |
| [01](01-adopt-decision-log.md) | Adopt ADRs with a decision log | accepted |
| [02](02-learning-approach.md) | Learning approach: lab project with the alternating theory and build loop | accepted |
| [03](03-flagship-todo-app.md) | Flagship lab app: the classic TODO app as an evolution ladder | accepted |
| [04](04-repository-layout.md) | Repository layout: knowledge and app separation | accepted |
| [06](06-async-persona-orchestration.md) | Add phase 6: async persona orchestration validation (Hermes Agent) | accepted |

## Planned

| ADR | Decision | Phase |
| --- | --- | --- |
| 05 | Orchestrator stack: hand-rolled C#/.NET worker vs framework | 2 |
| 07 | Spec schema for the declarative YAML app spec | 4 |
| 08 | Persona orchestration adoption: hand-rolled, Hermes, or hybrid | 6 |

## Candidate ideas not yet promoted to ADRs

- Agent-to-agent artifact and message format (phase 2)
- Model routing policy per role, with cost caps (phase 3)
- Benchmark definition: the fixed 5-spec set as the factory eval (phase 3)
- Template catalog structure and app types (phase 4)
- Product layout: branch-per-product vs monorepo folder, plus CI for generated code (phase 4)
- Human-in-the-loop gate placement in the pipeline (phase 4)
- Tracing and observability stack for agent runs (phase 5)
- Phase-gate outcomes that change target, stack or scope (ongoing)
