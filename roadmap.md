# App Factory Lab: Roadmap

Goal: understand how app factories with AI agents work by building one, with a short theory module before each build step. Budget: 3 to 5 hours per week, about 12 weeks.

## Proposed target

A declarative tool factory for the homelab.

Input: a YAML spec describing a small tool (name, type, endpoints, schedule, storage).
Output: a small containerized .NET web tool with tests, a Dockerfile, and a GitHub Actions pipeline, ready for declarative deployment in your homelab.

Why this target:

- It matches your stack, so you judge the generated code instead of learning a new language.
- It matches your declarative preferences: spec first, template catalog, GitOps flow.
- Each product is small enough for an agent pipeline to finish in one run, and real enough to give honest feedback.

First three products:

1. Certificate expiry watcher: checks TLS certs on your services, exposes a status page.
2. Backup status page: collects backup job results, shows last run per target.
3. Webhook relay: receives webhooks, filters them, forwards to homelab services.

## Target pipeline

```mermaid
flowchart LR
  spec["YAML app spec"] --> planner["Planner agent"]
  planner --> architect["Architect agent: picks template"]
  architect --> coder["Coder agent: fills template"]
  coder --> tester["Executor: build + test"]
  tester -->|failure| coder
  tester -->|pass| reviewer["Reviewer agent"]
  reviewer -->|changes| coder
  reviewer -->|approve| git["Git commit + CI"]
  git --> deploy["Homelab deployment"]
```

## Ground rules

- Alternating loop. Each phase: about 1 hour theory, 2 to 3 hours build, 30 to 45 minutes write-up.
- Git is the source of truth. The Vibe Work project is a working space: research chats and drafts live there, durable output is committed to the repo.
- One ADR for every stack or design decision. No silent changes.
- Openness mechanism: each phase ends with a gate where you may change target, stack, or scope. Write an ADR if the change is structural. Nothing in this plan is fixed.
- Failure is data. When the factory produces broken output, the note about why is the actual learning artifact.

## Repository layout

```
app-factory-lab/
  README.md
  roadmap.md            (this document)
  docs/
    landscape.md
    theory/phase-1-loop.md, phase-2-orchestration.md, ...
    retrospective.md    (phase 6)
  adr/0001-orchestrator-stack.md, ...
  experiments/01-single-agent/, ...
  factory/              (orchestrator, from phase 2)
  specs/                (YAML app specs, from phase 4)
  templates/            (app templates, from phase 4)
```

## Phases

### Phase 0: Setup (one session)

- Create a private Git repository and a Vibe Work project named App Factory Lab. Put the ground rules into the project instructions.
- Commit roadmap.md, README, ADR template, .editorconfig.
- Open the repo in Vibe Code. All build sessions run there.

### Phase 1: Foundations and the single-agent loop (weeks 1 to 2)

- Theory: what an agent loop is: model, tool calls, termination, context window. Skim the MetaGPT paper, the ChatDev repository, SWE-agent, and the Mistral agents documentation.
- Build: one script calls the Mistral API and asks a single agent to generate a tiny .NET console tool from a one-paragraph spec. No orchestrator. Run the output, record what breaks.
- Checkpoint question: what share of attempts compile, and what breaks the rest?
- Output: experiments/01-single-agent/, docs/theory/phase-1-loop.md.

### Phase 2: Multi-agent pipeline (weeks 3 to 4)

- Theory: orchestration patterns: linear pipeline, hierarchical roles, graph. How MetaGPT assigns roles, how LangGraph models the same thing as a graph. Context passing between agents.
- Build: orchestrator with three roles: planner, coder, reviewer. Artifacts pass as structured messages and files.
- Stack decision (ADR 0001): hand-rolled C#/.NET worker first, so the loop mechanics stay visible. Frameworks like LangGraph hide exactly the parts you are trying to learn. Revisit at the phase gate.
- Checkpoint question: where does quality actually improve, and where does the reviewer agent only add latency?
- Output: factory/, adr/0001.

### Phase 3: Feedback loop and evals (weeks 5 to 6)

- Theory: self-correction loops, test-driven agent workflows, eval harness basics, model routing (small model for review, large model for code), cost and latency control.
- Build: executor step runs dotnet build and dotnet test, feeds errors back to the coder agent with a retry budget. Fix a set of 5 specs as the benchmark.
- Metric: pass rate on the benchmark, with and without the feedback loop.
- Output: docs/theory/phase-3-evals.md, benchmark results in docs/.

### Phase 4: The factory shape (weeks 7 to 8)

- Theory: declarative spec design, template catalogs, human-in-the-loop gates, GitOps for generated code.
- Build: specs/ with a real schema (ADR 0003), templates/ with three app types: web API, worker, CLI. The pipeline emits one git branch or folder per product, with CI. First product: certificate expiry watcher, deployed through your existing homelab setup.
- Checkpoint question: which parts of the spec genuinely drive generation, and which does the model ignore?
- Output: specs/, templates/, first deployed tool.

### Phase 5: Hardening (weeks 9 to 10)

- Theory: guardrails, prompt injection in generated code, tracing and observability for agent runs, and when agents are the wrong tool.
- Build: cost caps per run, tracing per agent step, one injection test case in the benchmark. Ship the remaining two tools.
- Metric: 3 of 3 tools running in the homelab with zero manual code edits after generation.
- Output: docs/theory/phase-5-hardening.md.

### Phase 6: Retrospective (weeks 11 to 12)

- Write docs/retrospective.md: what held up from the theory, what to adopt in Prospera and the homelab, what to drop.
- Decide: keep as a hobby factory, productionize parts, or archive the learnings and stop.
- Optional: store stable preferences in Vibe Knowledge, and turn the recurring phase-notes workflow into a Vibe skill.

## Where things run

- Vibe Work project: research chats, deep research reports for theory modules, drafting notes.
- Vibe Code: all build sessions on the local repo, commits, branches, PRs.
- Mistral API: the agents themselves, through the SDK chosen in ADR 0001.
- Studio: optional experiment from phase 5 on, to compare hand-rolled agents with managed agents and workflows.

## Starting reading list

- MetaGPT paper: https://arxiv.org/abs/2308.00352
- ChatDev repository: https://github.com/OpenBMB/ChatDev
- SWE-agent: https://swe-agent.com
- LangGraph: https://langchain-ai.github.io/langgraph/
- Mistral agents: https://docs.mistral.ai/studio/agents
- Factory.ai (product example): https://factory.ai
