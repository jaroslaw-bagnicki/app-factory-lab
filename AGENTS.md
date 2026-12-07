# AGENTS.md

Rules for AI coding agents working in this repository.

## Project

App Factory Lab: a learning project that builds an app factory driven by AI agents. The plan is roadmap-draft.md, the decision log is adr/README.md. Read both before any structural change.

## Layout

- knowledge/: learning artifacts. Phase notes: knowledge/theory/phase-N-topic.md.
- adr/: one file per decision, two-digit numbers, template in knowledge/adr-template.md.
- experiments/: one folder per experiment, with a README and raw outputs.
- app/: the factory application: orchestrator code, app/specs/, app/templates/.

## Rules

- Nothing destined for this public repository may contain secrets or private environment details: tokens, hostnames, IP addresses, ports, or internal paths. This applies to code, specs, configs, docs, notes, and commit messages.
- No silent design decisions: for a stack or design change, write an ADR (adr/NN-slug.md) using knowledge/adr-template.md, and update adr/README.md.
- Failure is data: when generated output breaks, record why in the relevant experiment folder or phase note.
- Conventional commit messages; commits and pushes are made by the repository owner.
- Do not modify roadmap-draft.md, ADRs, or phase notes unless explicitly asked.

## Build and test

No application code yet; the orchestrator lands in app/ from phase 2. When it exists, dotnet build and dotnet test apply.
