# App Factory Lab

Learning project: understand app factories with AI agents by building one.
The plan is the living draft [roadmap-draft.md](roadmap-draft.md).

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
  AGENTS.md           # rules for AI coding agents
  roadmap-draft.md    # learning plan, draft
  knowledge/
    landscape.md      # phase 1: ecosystem map
    theory/           # phase notes
    adr-template.md
    retrospective.md  # phase 7
  adr/                # ADRs; decision log in adr/README.md
  experiments/        # one folder per experiment, with its own README
  app/                # the factory application (ADR 04)
    specs/            # declarative app specs (phase 4)
    templates/        # app templates (phase 4)
```

## Docs conventions

- Phase notes: knowledge/theory/phase-N-topic.md
- Decisions: adr/NN-slug.md (template: knowledge/adr-template.md)
- Experiments: experiments/NN-slug/ with a README and raw outputs

## Public repo rules

- No secrets or private environment details in this repository: tokens, hostnames, IP addresses, ports, or internal paths. Environment-specific configuration stays outside the repo, in local env files ignored by git.
- Before every commit, check specs and generated code against this rule. The test: could a stranger use this information to reach a private system?

## Vibe integration

- Build sessions: Vibe Code on this local repo.
- Research and drafting: the Vibe Work project; conclusions land as commits here.
- The plan file is roadmap-draft.md. Git is the only version; the roadmap canvas is a frozen snapshot and is not updated anymore.
