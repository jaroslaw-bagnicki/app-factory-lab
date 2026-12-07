# ADR 02: Learning approach: lab project with the alternating theory and build loop

- Status: accepted
- Date: 2026-12-07

## Context

Two directions were on the table at the start: build a real application hands-on and learn app factories from the friction, or run a structured learning project that starts from theory. Pure hands-on tends to produce undocumented trial and error. Pure theory stays abstract for this topic, because orchestration quality is only visible in generated output.

## Decision

Run App Factory Lab as a learning project anchored by an authored roadmap (roadmap-draft.md). The working rhythm is the alternating loop: each phase pairs a short theory module (about 1 h) with a build checkpoint (2 to 3 h) and a written note (30 to 45 min). Git is the durable knowledge store; the Vibe Work project is the working space. Each phase ends with a gate where target, stack, or scope may change.

## Consequences

- Theory lands in knowledge/, evidence lands in experiments/ and app/, and every phase produces a dated artifact.
- The roadmap is a living draft, not a contract; phase gates keep the project open to new directions.
- The cadence fits the 3 to 5 hours per week budget and keeps each phase finishable within its slot.
- This decision was authored later than the ADRs it precedes; the renumbering to narrative order was deliberate and is visible in git history.
