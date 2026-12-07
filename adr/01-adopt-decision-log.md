# ADR 01: Adopt ADRs with a decision log

- Status: accepted
- Date: 2026-12-07

## Context

The project's ground rules require one ADR per stack or design decision with no silent changes, but nothing yet records the decision mechanism itself. Early decisions were tracked only as roadmap text and planned-ADR placeholders, which invites numbering drift and undocumented choices.

## Decision

Adopt architecture decision records as the project's decision log. The log lives in adr/ with adr/README.md as its index. Each decision gets one file, numbered in authoring order, written from knowledge/adr-template.md, with statuses proposed, accepted, rejected, or superseded. Structural changes discovered at phase gates land as an ADR with or before the change they describe.

## Consequences

- Every structural decision is findable and dated; the roadmap references ADR numbers, and the ADRs explain why.
- Numbers follow authoring order, not planning order: planned numbers in the index are provisional until the ADR is written.
- Slight ceremony per decision, accepted in exchange for no silent changes.
