> [!IMPORTANT]
> **Archived 2026-07-24.** This was a design specification with no source code, and both
> halves of its thesis were already implemented — capture→consolidate→retrieve in
> [evolving-memory](https://github.com/EvolvingAgentsLabs/evolving-memory), scoring and
> evolution gating in skillos's systemcontrol plugin.
>
> The metric design survived as
> [`evolving-memory/docs/EVAL_SPEC.md`](https://github.com/EvolvingAgentsLabs/evolving-memory/blob/main/docs/EVAL_SPEC.md).

---

# agent-loadout

**Status:** Design specification / pre-implementation. v0.1 in progress.

An engine that curates the optimal configuration of sub-agents, skills, and knowledge-base slices for a given plan — learned from execution history, validated by a security pass, delivered as markdown.

## The thesis in one paragraph

Existing agent orchestration frameworks (LangGraph, CrewAI, AutoGen, Mastra) let developers *define* configurations of agents and tools. They do not *learn* configurations from execution history. `agent-loadout` inverts this: you describe a plan, and the engine selects, composes, and optimizes the configuration based on which configurations historically produced the best outcomes for similar plans — then runs a security and validation pass before delivering the configuration to the consuming agent.

This is the same conceptual move [Evolving Memory](https://github.com/EvolvingAgentsLabs/evolving-memory) made for reasoning. RAG retrieves documents; Evolving Memory retrieves causal trajectories. Existing frameworks load static configurations; `agent-loadout` retrieves consolidated configurations. The mechanism (capture → dream → consolidate → retrieve) is the same. The object being consolidated is different.

## Ecosystem

`agent-loadout` sits on top of two existing EvolvingAgentsLabs projects:

- **[evolving-memory](https://github.com/EvolvingAgentsLabs/evolving-memory)** — Cognitive Trajectory Engine. Provides the ISA, VM, dream engine, topological graph, router, and storage that `agent-loadout` extends.
- **[skillos](https://github.com/EvolvingAgentsLabs/skillos)** — Markdown conventions for agents, skills, and knowledge bases. `agent-loadout` consumes and produces objects in this format.

```
┌──────────────────────────────────────────────────────────────┐
│  agent-loadout (this repo)                                   │
│  - Configuration capture, consolidation, retrieval           │
│  - Security & validation pass                                │
│  - Plan execution runtime                                    │
│  - Domain adapters                                           │
└────────────────┬─────────────────────────┬───────────────────┘
                 │                         │
                 │ depends on              │ uses format of
                 ▼                         ▼
    ┌─────────────────────────┐  ┌──────────────────────────┐
    │  evolving-memory        │  │  skillos                 │
    └─────────────────────────┘  └──────────────────────────┘
```

## Design documents

This repo currently contains the design specification. Start here:

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — Extended data model. How to extend Evolving Memory's ISA, VM, dream engine, and router to consolidate *configurations* alongside *trajectories*.
- **[BENCHMARK.md](./BENCHMARK.md)** — Cognitive Configuration Benchmark (CCB). The validation story: Cost per Successful Plan (CPSP) across four systems (vanilla Claude, hardcoded config, RAG-selected config, agent-loadout) plus the differentiating Learning Slope metric. Domains: candidate screening and competitive intelligence.
- **[DEMO_BIOENG.md](./DEMO_BIOENG.md)** — Medical-device viability showcase demo. Not a benchmark; a single-execution demo designed for distribution.

## Status

Pre-implementation. The three design documents above are the specification; implementation starts from them. See `ARCHITECTURE.md` section 10 for the recommended implementation order.

## License

TBD.
