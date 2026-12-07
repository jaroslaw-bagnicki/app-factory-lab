# App Factory Lab

Learning project: understand app factories with AI agents by building one.
The plan and its source of truth is [roadmap.md](roadmap.md).

## Ground rules

- Each phase: about 1 h theory, 2 to 3 h build, 30 to 45 min write-up.
- Git is the durable store. The Vibe Work project "App Factory Lab" is a working space only; durable output is committed here.
- One ADR per stack or design decision. No silent changes.
- Each phase gate may change target, stack, or scope. Structural changes get an ADR.
- Failure is data: when generated output breaks, the note about why is the learning artifact.

## Layout

```
app-factory-lab/
  README.md
  roadmap.md          # learning plan, source of truth
  docs/
    landscape.md      # phase 1: ecosystem map
    theory/           # phase notes
    adr-template.md
    retrospective.md  # phase 6
  adr/                # architecture decision records
  experiments/        # one folder per experiment, with its own README
  factory/            # the orchestrator (phase 2+)
  specs/              # declarative app specs (phase 4)
  templates/          # app templates (phase 4)
```

## Docs conventions

- Phase notes: docs/theory/phase-N-topic.md
- Decisions: adr/NNNN-slug.md (template: docs/adr-template.md)
- Experiments: experiments/NN-slug/ with a README and raw outputs

## Public repo rules

- No internal hostnames, IP addresses, ports, tokens, or file paths from the homelab in this repo. Environment-specific configuration stays in the homelab repo or in local env files ignored by git.
- Before every commit, check specs and generated code against this rule. The test: could a stranger use this information to reach the homelab?

## Vibe integration

- Build sessions: Vibe Code on this local repo.
- Research and drafting: the Vibe Work project; conclusions land as commits here.
- roadmap.md is mirrored in the App Factory Lab roadmap canvas. On conflict, the git version wins.
