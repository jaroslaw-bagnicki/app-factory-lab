# App Factory Lab: Roadmap

Goal: understand how app factories with AI agents work by building one, with a short theory module before each build step. Budget: 3 to 5 hours per week, about 14 weeks.

## Proposed target

A declarative tool factory for the homelab.

Input: a YAML spec describing a small tool (name, type, endpoints, schedule, storage).
Output: a small containerized .NET web tool with tests, a Dockerfile, and a GitHub Actions pipeline, ready for declarative deployment in your homelab.

Why this target:

- It matches your stack, so you judge the generated code instead of learning a new language.
- It matches your declarative preferences: spec first, template catalog, GitOps flow.
- Each product is small enough for an agent pipeline to finish in one run, and real enough to give honest feedback.

Products:

1. Flagship: the classic TODO app, the eternal learning app, chosen deliberately so the domain adds zero risk and all attention goes to the factory. Built as an evolution ladder: v1 console CRUD, v2 web API with SQLite and migrations, v3 web UI with auth, v4 regeneration with schema changes.
2. Value product: certificate expiry watcher, checks TLS certs on your services, exposes a status page. Keeps one real homelab deployment in the loop.

Accepted caveat: the TODO domain is the most rehearsed app in model training data, so v1 output will be strong regardless of factory quality and proves little. The meaningful measurements start at evolution: regenerating an existing app with schema changes while data and tests survive.

## Target pipeline

```mermaid
flowchart LR
  spec["YAML app spec"] --> planner["Planner agent: tasks from spec"]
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
  AGENTS.md              (rules for AI coding agents)
  roadmap-draft.md      (this document)
  knowledge/
    landscape.md
    theory/phase-1-loop.md, phase-2-orchestration.md, ...
    retrospective.md    (phase 7)
  adr/04-repository-layout.md, ...
  experiments/01-single-agent/, ...
  app/                  (the factory application, ADR 04)
    specs/              (YAML app specs, from phase 4)
    templates/          (app templates, from phase 4)
```

## Phases

### Phase 0: Setup (one session)

- Create a private Git repository and a Vibe Work project named App Factory Lab. Put the ground rules into the project instructions.
- Commit roadmap.md, README, ADR template, .editorconfig.
- Open the repo in Vibe Code. All build sessions run there.

### Phase 1: Foundations and the single-agent loop (weeks 1 to 2)

- Theory: what an agent loop is: model, tool calls, termination, context window. Skim the MetaGPT paper, the ChatDev repository, SWE-agent, and the Mistral agents documentation. Get the basics of spec-driven development (SDD): requirements, design, and tasks as the source of truth that agents implement and validate against.
- Build: one script calls the Mistral API and asks a single agent to generate a tiny .NET console tool from a one-paragraph spec. No orchestrator. Run the output, record what breaks.
- Checkpoint question: what share of attempts compile, and what breaks the rest?
- Output: experiments/01-single-agent/, knowledge/theory/phase-1-loop.md.

### Phase 2: Multi-agent pipeline (weeks 3 to 4)

- Theory: orchestration patterns: linear pipeline, hierarchical roles, graph. How MetaGPT assigns roles, how LangGraph models the same thing as a graph. Context passing between agents.
- Build: orchestrator with three roles: planner, coder, reviewer. Artifacts pass as structured messages and files.
- Stack decision (ADR 06): hand-rolled C#/.NET worker first, so the loop mechanics stay visible. Frameworks like LangGraph hide exactly the parts you are trying to learn. Revisit at the phase gate.
- Checkpoint question: where does quality actually improve, and where does the reviewer agent only add latency?
- Output: app/, adr/06.

### Phase 3: Feedback loop and evals (weeks 5 to 6)

- Theory: self-correction loops, test-driven agent workflows, eval harness basics, model routing (small model for review, large model for code), cost and latency control.
- Build: executor step runs dotnet build and dotnet test, feeds errors back to the coder agent with a retry budget. The benchmark set is fixed at 5 specs: the four TODO ladder versions plus the certificate watcher spec.
- Metric: pass rate on the benchmark, with and without the feedback loop.
- Output: knowledge/theory/phase-3-evals.md, benchmark results in knowledge/.

### Phase 4: The factory shape (weeks 7 to 8)

- Theory: spec-driven development as the factory's SDLC: the spec is the source of truth, agents derive design and task lists from it, and code is validated against it. Study how GitHub Spec Kit and Kiro structure specify, plan, implement. Template catalogs, human-in-the-loop gates, GitOps for generated code.
- Build: app/specs/ with a real schema (ADR 07), app/templates/ with three app types: web API, worker, CLI. The pipeline validates each spec, derives tasks from it, then emits one git branch or folder per product, with CI. First products: the TODO app at v2 and the certificate expiry watcher, deployed through your existing homelab setup.
- Checkpoint question: which parts of the spec genuinely drive generation, and which does the model ignore?
- Output: app/specs/, app/templates/, first deployed tool.

### Phase 5: Hardening (weeks 9 to 10)

- Theory: guardrails, prompt injection in generated code, tracing and observability for agent runs, and when agents are the wrong tool.
- Build: cost caps per run, tracing per agent step, one injection test case in the benchmark. Ship the remaining two tools.
- Metric: both products (TODO at v3, certificate watcher) running in the homelab with zero manual code edits after generation.
- Output: knowledge/theory/phase-5-hardening.md.

### Phase 6: Async persona orchestration (weeks 11 to 12)

- Theory: long-running autonomous agents: asynchronous, message-driven orchestration; agent profiles with per-role model assignment; human-in-the-loop through chat channels. Study Hermes Agent: gateway, profiles, multi-model routing, security model.
- Build: deploy the factory roles as Hermes Agent profiles, each with its own model assignment, and run the pipeline overnight on a VPS or the homelab. Discord is the observation and intervention channel; artifacts and state stay in git, never in chat. The bot token lives in environment configuration, never in the repo.
- Validation: re-run the 5-spec benchmark from phase 3 through both pipelines and compare pass rate, cost, latency, and supervision value.
- Checkpoint question: does the async persona model improve results, or mainly the experience of supervising them?
- Output: experiments/06-hermes-personas/, adoption decision in adr/08.

### Phase 7: Retrospective (weeks 13 to 14)

- Write knowledge/retrospective.md: what held up from the theory, what to adopt in Prospera and the homelab, what to drop.
- Decide: keep as a hobby factory, productionize parts, or archive the learnings and stop.
- Optional: store stable preferences in Vibe Knowledge, and turn the recurring phase-notes workflow into a Vibe skill.

## Where things run

- Vibe Work project: research chats, deep research reports for theory modules, drafting notes.
- Vibe Code: all build sessions on the local repo, commits, branches, PRs.
- Mistral API: the agents themselves, through the SDK chosen in ADR 06.
- Studio: optional experiment from phase 5 on, to compare hand-rolled agents with managed agents and workflows.

## Starting reading list

- MetaGPT paper: https://arxiv.org/abs/2308.00352
- ChatDev repository: https://github.com/OpenBMB/ChatDev
- SWE-agent: https://swe-agent.com
- LangGraph: https://langchain-ai.github.io/langgraph/
- Mistral agents: https://docs.mistral.ai/studio/agents
- GitHub Spec Kit: https://github.com/github/spec-kit
- Kiro: https://kiro.dev
- Factory.ai (product example): https://factory.ai
- Hermes Agent: https://github.com/nousresearch/hermes-agent (multi-agent docs: https://hermes-agent.ai/features/multi-agent)
