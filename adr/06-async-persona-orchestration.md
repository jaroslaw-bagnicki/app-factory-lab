# ADR 06: Add a validation phase for async persona orchestration (Hermes Agent)

- Status: accepted
- Date: 2026-12-07

## Context

The original roadmap ends at the retrospective. A demonstrated alternative to the hand-rolled synchronous pipeline is long-running, persona-based orchestration on top of Hermes Agent: agent profiles with per-role LLM models, a messaging gateway with Discord as the observation channel, and runs that survive the workstation being off. The pattern is proven for business automation; its value for an app factory is unvalidated.

The factory's core needs it could serve: overnight runs on long specs, human-in-the-loop intervention during runs, and per-role model routing for cost control.

## Decision

Add phase 6 (weeks 11 to 12) to the roadmap: re-implement the factory pipeline as Hermes Agent profiles with Discord as the human-facing channel, and validate against the phase 3 benchmark before the retrospective. The retrospective moves to phase 7 (weeks 13 to 14). The hand-rolled orchestrator remains the reference implementation for phases 2 to 5.

## Consequences

- The roadmap grows from about 12 to about 14 weeks.
- Adoption is a phase-gate decision made on benchmark data: keep the hand-rolled pipeline, adopt Hermes for overnight runs, or hybrid (ADR 08).
- Discord is an observation and intervention channel, not the artifact bus: git stays the source of truth for every artifact and decision.
- New external dependency: Hermes Agent is young (v0.x at the time of writing), so the experiment pins a specific version.
- Security: the Discord bot token and API keys live in environment configuration only, never in the repo (public repo rules).

## References

- Inspiration, video: "HERMES to POZIOM 1. WIĘKSZOŚĆ jest na POZIOMIE 3." by AI bez jaj: https://www.youtube.com/watch?v=ULPMRfWS0PQ
- Hermes Agent repository: https://github.com/nousresearch/hermes-agent
- Hermes Agent multi-agent documentation: https://hermes-agent.ai/features/multi-agent
