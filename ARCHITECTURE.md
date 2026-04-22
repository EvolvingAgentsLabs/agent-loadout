# Artifact 1 — Extended Data Model: From Trajectory Memory to Configuration Memory

**Project:** agent-loadout (working name)
**Audience:** Claude Code building this project from scratch
**Status:** Design specification, v0.2
**Depends on:** evolving-memory (CTE), skillos (markdown format conventions)

---

## 0. Read this first

This document specifies how to extend the [Evolving Memory](https://github.com/EvolvingAgentsLabs/evolving-memory) Cognitive Trajectory Engine (CTE) so it consolidates not only *reasoning trajectories* but also the *agent + skill + knowledge-base configuration* that produced each trajectory. The goal is a new project (`agent-loadout`) that depends on CTE and uses [SkillOS](https://github.com/EvolvingAgentsLabs/skillos) markdown conventions as the format for its objects.

You are reading this in order to build the project. Read sections 1-3 to understand what we are building and why. Read sections 4-9 for concrete implementation specifications. Section 10 is the recommended implementation order.

If you find a place where the existing CTE codebase already provides what is described here, prefer extending CTE over reimplementing. The goal of `agent-loadout` is to be a thin layer over CTE plus a new VM/router behavior — not a rewrite.

---

## 1. The thesis in one paragraph

CTE today consolidates trajectories of *(reasoning, action, result)*. That works for procedural memory of how to solve a problem step-by-step. But in production, an agent solving a real plan has another decision to make *before* it reasons: which sub-agents, skills, and knowledge-base slices to load into context. Today this configuration is hand-tuned by developers. We want to make it learned, the same way CTE makes reasoning paths learned. The agent-loadout project is the engine that, given a plan or task, returns the optimal markdown configuration of (sub-agents + skills + KB slice) by consolidating which configurations historically produced the best outcomes for similar plans, then runs a security and validation pass before delivering the configuration to the consuming agent.

## 2. Why this is not just orchestration

Existing orchestration frameworks (LangGraph, CrewAI, AutoGen, Mastra) let developers *define* configurations of agents and tools. They do not *learn* configurations from execution history. The frameworks are static factories: you write what agents to use, and the framework runs them. agent-loadout inverts this: you describe a plan, and the engine selects/composes/optimizes the configuration based on what worked before for similar plans. The orchestration *itself* becomes the consolidated knowledge.

This is the same conceptual move that CTE made for reasoning. RAG retrieves documents; CTE retrieves causal trajectories. Existing frameworks load static configurations; agent-loadout retrieves consolidated configurations. The mechanism (capture → dream → consolidate → retrieve) is the same. The object being consolidated is different.

## 3. Architectural relationship to existing repos

```
┌──────────────────────────────────────────────────────────────┐
│  agent-loadout (THIS PROJECT)                                │
│  - Configuration capture, consolidation, retrieval           │
│  - Security & validation pass                                │
│  - Plan execution runtime                                    │
│  - Domain adapters                                           │
└────────────────┬─────────────────────────┬───────────────────┘
                 │                         │
                 │ depends on              │ uses format of
                 ▼                         ▼
    ┌─────────────────────────┐  ┌──────────────────────────┐
    │  evolving-memory (CTE)  │  │  skillos                 │
    │  - ISA, VM, dream       │  │  - Markdown conventions  │
    │  - Topological graph    │  │  - Agent / Skill / KB    │
    │  - Router               │  │    file structure        │
    └─────────────────────────┘  └──────────────────────────┘
```

agent-loadout reuses CTE's ISA, VM, dream engine, router, and storage. It extends them with new opcodes, new node types, and a new router decision class. It uses SkillOS markdown conventions for the format of agents, skills, and KB chunks that get consolidated and retrieved.

## 4. New domain objects

Three new conceptual objects sit alongside CTE's existing Trace, ParentNode, ChildNode, and ThoughtEdge.

### 4.1 ConfigurationNode

A consolidated record of *"this configuration of agents + skills + KB slice produced this outcome on this kind of plan."* Unlike a CTE ParentNode (which represents a strategy of reasoning), a ConfigurationNode represents a strategy of *resource selection*.

```python
@dataclass
class ConfigurationNode:
    id: str  # uuid
    isa_version: str  # follows CTE convention
    plan_signature: str  # natural-language description of the plan family
    plan_signature_embedding: list[float]  # 768-dim, same encoder as CTE

    # The actual loadout
    agent_refs: list[AgentRef]  # ordered; first is typically the lead
    skill_refs: list[SkillRef]
    kb_slice: KBSlice  # describes what KB content was loaded

    # Outcome statistics (analogous to ParentNode confidence/success_rate)
    plans_executed: int  # how many times this config was used
    success_rate: float  # 0.0-1.0
    avg_cost_usd: float  # average $ to execute
    avg_steps: int  # average plan steps
    avg_continuity_score: float  # for plans where continuity matters

    # Contextual conditions where this config performs well
    domain: str  # 'recruiting' | 'competitive_intel' | 'legal' | ...
    constraints_satisfied: list[str]  # ['EEOC-compliant', 'public-data-only', ...]

    # Lineage and learning
    confidence: float  # base confidence, accumulates with successful merges
    fidelity: float  # source weight; real execution=1.0, simulated=0.5
    version: int  # merge counter
    derived_from: list[str]  # parent ConfigurationNode ids if this evolved
    created_at: str
    last_used_at: str
```

```python
@dataclass
class AgentRef:
    """Reference to a SkillOS-format agent markdown file."""
    skillos_path: str  # 'system/agents/foo.md' or 'projects/X/components/agents/Y.md'
    role_in_config: str  # 'lead' | 'reviewer' | 'researcher' | ...
    invocation_order: int
    content_hash: str  # to detect drift if the underlying agent file changes

@dataclass
class SkillRef:
    skillos_path: str  # 'components/skills/algorithmic-art/SKILL.md'
    invoked_by_agent: str | None  # which agent in agent_refs uses it; None=any
    content_hash: str

@dataclass
class KBSlice:
    """Describes which portion of the customer's knowledge base was loaded.
    The KB itself is markdown organized hierarchically (Karpathy's wiki pattern)."""
    root_paths: list[str]  # e.g. ['kb/roles/engineering/', 'kb/competitors/saas/']
    excluded_paths: list[str]  # explicit exclusions
    max_depth: int  # how deep to recurse from each root
    estimated_tokens: int  # for cost prediction
    content_signature: str  # hash of content selected, for cache invalidation
```

### 4.2 ExecutionTrace (extends CTE TraceEntry)

When a plan executes with a given configuration, the trace records *not just what reasoning happened* but *which configuration was used and what its components contributed*.

```python
@dataclass
class ExecutionTrace(TraceEntry):
    # Inherited from CTE TraceEntry: id, session_id, hierarchy_level, goal,
    # actions, outcome, isa_version, ...

    # New fields
    config_node_id: str  # the ConfigurationNode used (or 'ad_hoc' if none)
    config_snapshot: dict  # full snapshot of agent_refs/skill_refs/kb_slice at exec time
    plan_text: str  # the original plan/task text
    plan_signature: str  # normalized signature for matching

    # Per-component contribution tracking
    component_invocations: list[ComponentInvocation]

    # Outcome decomposition
    cost_usd: float
    plan_steps_total: int
    plan_steps_succeeded: int
    plan_steps_failed: int
    customer_outcome: str  # 'success' | 'partial' | 'failure' | 'escalated'
    customer_satisfaction: int | None  # 1-5 if available

@dataclass
class ComponentInvocation:
    """Records that a specific agent or skill was invoked, what it received,
    what it returned, and how it contributed to the outcome.
    This is what enables learning about WHICH components worked WELL."""
    component_type: str  # 'agent' | 'skill'
    component_path: str  # SkillOS path
    invocation_index: int  # ordering within the trace
    input_tokens: int
    output_tokens: int
    latency_ms: int
    inferred_contribution: str  # 'critical' | 'helpful' | 'noise' | 'failure_cause'
    # 'inferred_contribution' is filled in during dream phase, not at runtime
```

### 4.3 ConfigurationEdge (extends CTE ThoughtEdge)

Edges between ConfigurationNodes and between ConfigurationNodes and CTE ParentNodes.

```python
@dataclass
class ConfigurationEdge:
    id: str
    from_node_id: str
    to_node_id: str
    edge_type: str  # see types below
    weight: float  # 0.0-1.0
    created_in_dream_cycle: str  # journal id for traceability

# Edge types (extending CTE EdgeType enum):
# 'COMPOSES_WITH'      - agent A in config X works well alongside agent B
# 'SUBSTITUTES_FOR'    - skill A is a viable replacement for skill B in config X
# 'REQUIRES_KB'        - this agent requires this KB slice to function
# 'DEGRADES_WITH'      - this combination degrades over context length
# 'CAUSAL_CONFIG'      - using config X for plan family P enables config Y for plan family Q
# 'EVOLVED_FROM'       - this configuration was produced by mutating an earlier one
# 'BLOCKED_BY_SECURITY' - this configuration was rejected by security pass
```

## 5. New ISA opcodes

Following CTE's pattern of extending ISA with new opcodes for new operations. Add a new opcode group `0x30-0x3F` for configuration operations. Bump CTE `ISA_VERSION` to `2.0` when this lands; provide MigrationTransform from 1.0 to 2.0.

```
# Configuration construction (used by Dream Engine REM phase)
BUILD_CONFIG     "<plan_signature>" "<domain>" <confidence>
                 → Creates a new ConfigurationNode, sets $LAST_CONFIG

ATTACH_AGENT     <config_id> "<skillos_path>" "<role>" <order>
                 → Adds AgentRef to a ConfigurationNode

ATTACH_SKILL     <config_id> "<skillos_path>" "<invoked_by_or_null>"
                 → Adds SkillRef to a ConfigurationNode

ATTACH_KB_SLICE  <config_id> "<root_paths_csv>" "<excluded_csv>" <max_depth>
                 → Sets KBSlice on a ConfigurationNode

# Configuration outcome recording (used by Dream Engine SWS phase)
RECORD_OUTCOME   <config_id> <success_rate> <avg_cost> <avg_steps>
                 → Updates outcome statistics on a ConfigurationNode

MARK_COMPONENT   <trace_id> <invocation_index> <contribution>
                 → Tags a ComponentInvocation as critical/helpful/noise/failure_cause
                 → contribution ∈ {critical, helpful, noise, failure_cause}

# Configuration consolidation
MERGE_CONFIG     <config_a> <config_b>
                 → Marks two similar configs for merging (similar to CTE GRP_NODE)

EVOLVE_CONFIG    <source_config> "<mutation_description>"
                 → Creates a new ConfigurationNode derived from source with a mutation
                 → Returns new config_id in $LAST_CONFIG
                 → Used when dream engine identifies an improvement opportunity

# Configuration retrieval (used by Cognitive Router at query time)
CONFIG_PTR       "<plan_text>"
                 → Search ConfigurationNode embeddings, return best match id

CONFIG_READ      <config_id>
                 → Return full config (agents, skills, kb_slice)

# Security & validation (used by Phase 5 Security Pass)
SEC_CHECK        <config_id> "<check_type>"
                 → Run a registered security check, return PASS|FAIL|WARN with reason
                 → check_types: 'attack_surface', 'consistency', 'compliance', 'functional'

SEC_CONSTRAINT   <config_id> "<constraint_description>"
                 → Attach a security-derived negative constraint to the config
                 → e.g. "Do not load this config when candidate name/photo is present (EEOC risk)"

SEC_BLOCK        <config_id> "<reason>"
                 → Mark config as unusable; creates BLOCKED_BY_SECURITY edge

SEC_APPROVE      <config_id> "<reviewer_or_auto>" "<scope>"
                 → Stamp config as security-approved for a scope
                 → scope examples: 'general', 'eeoc-compliant', 'public-data-only'
```

## 6. Extended Dream Engine phases

CTE has 5 phases (0: Migration, 1: SWS, 2: REM, 3: Consolidation, 4: Compaction). agent-loadout extends each and adds Phase 5.

### Phase 0 — Migration (unchanged from CTE, except add 1.0→2.0 transform)

When CTE bumps to ISA 2.0, register a migration that walks legacy ParentNodes and identifies any that are *implicitly* configurations (e.g., a strategy that explicitly mentions "use agent X with skill Y"). Lift those into proper ConfigurationNodes. Keep the original ParentNode; create the new ConfigurationNode and a `EVOLVED_FROM` edge.

### Phase 1 — SWS (Curation), extended

In addition to extracting negative constraints from failure traces (existing CTE behavior), now also:

1. For each ExecutionTrace, walk component_invocations and emit `MARK_COMPONENT <trace_id> <idx> <contribution>` opcodes. The LLM (dreaming_llm) decides per-component whether each invocation was critical, helpful, noise, or the cause of failure.
2. For failed configurations, extract the *configuration-level* constraint: "Do not use config X for plan family Y because [reason]". Different from CTE's reasoning-level constraints — these are about resource selection, not actions taken.
3. For traces that exceeded a cost threshold significantly, mark them for `EVOLVE_CONFIG` consideration in REM.

### Phase 2 — REM (Hierarchical Chunking), extended

In addition to building ParentNodes and ChildNodes for reasoning trajectories (existing), now also:

1. Cluster ExecutionTraces by `plan_signature_embedding` similarity. For each cluster of size N≥3 that does not yet have a ConfigurationNode, emit `BUILD_CONFIG` followed by `ATTACH_*` opcodes. This is how new configurations enter the graph.
2. For clusters that already have a ConfigurationNode but a trace in the cluster outperformed the others, emit `EVOLVE_CONFIG` to propose a mutation (e.g., "add this skill that the winning trace used"; "remove this agent that the losing traces used").
3. Emit `RECORD_OUTCOME` to update statistics on existing ConfigurationNodes.

### Phase 3 — Consolidation (Topological Wiring), extended

In addition to embedding parent nodes and creating IS_CHILD_OF/NEXT_STEP edges (existing), now also:

1. Embed `plan_signature` of each ConfigurationNode using the same encoder CTE uses. Store in the same FAISS index but tagged with `node_type=configuration` for filtering.
2. Detect MERGE candidates among ConfigurationNodes (cosine similarity of plan_signature_embedding > 0.85 AND domain match AND overlapping agent_refs) and emit `MERGE_CONFIG`.
3. Discover and create new edge types:
   - `COMPOSES_WITH` between agents that frequently appear together in successful configs
   - `SUBSTITUTES_FOR` between skills that appear in similar roles across configs
   - `CAUSAL_CONFIG` when configs in domain X consistently precede configs in domain Y in the same project lifecycle

### Phase 4 — Compaction (unchanged from CTE)

Apply CTE's existing compaction to ConfigurationNode `plan_signature` text the same way it applies to ParentNode summaries. Verbose plan signatures get compressed by the LLM after enough versions accumulate.

### Phase 5 — Security & Validation Pass (NEW)

This is the differentiating phase. Runs after Compaction. For every ConfigurationNode that was created or modified in this dream cycle, execute the registered security checks:

1. **Attack-surface check** — Does this configuration expose tools, KB slices, or sub-agent capabilities that exceed what the customer's plan family requires? Emit `SEC_CHECK <id> attack_surface`. If FAIL, emit `SEC_BLOCK` and `SEC_CONSTRAINT`.
2. **Consistency check** — Do the system prompts of the bundled sub-agents contradict each other? (e.g., one says "always escalate" and another says "never escalate"). Emit `SEC_CHECK <id> consistency`.
3. **Compliance check** — Does the KB slice respect the customer's data residency, regulatory scope, and PII boundaries? Emit `SEC_CHECK <id> compliance`. This is the check that gates regulated-domain adoption (recruiting/EEOC, healthcare/HIPAA, finance/SOX, etc.).
4. **Functional check** — Does this configuration historically produce the outputs the customer's plan expects, or does it have known biases that drift toward different outcomes? Emit `SEC_CHECK <id> functional`.

Configurations that pass all four checks get `SEC_APPROVE` opcodes attached with their approved scope. Configurations that fail get blocked with reasoning attached. The router will refuse to return blocked configurations.

This phase is what makes the engine *deliverable into regulated environments*. Recruiting in particular is a heavily regulated domain (EEOC in the US, equivalent frameworks in EU/Canada/UK) where unconscious bias from sub-agent prompts or KB content can produce legal liability. A configuration that quietly leaks protected attributes (name, age, gender markers, photos) into screening logic is a compliance violation. The security pass catches these before the configuration is ever used in production.

## 7. Extended Cognitive Router

CTE's router today returns one of three paths: `ZERO_SHOT`, `MEMORY_TRAVERSAL`, `CONTEXT_JUMP`. agent-loadout extends this with a new dimension: it *also* returns a configuration.

### New router decision shape

```python
@dataclass
class LoadoutDecision:
    # Existing CTE path (preserved for backward compatibility with reasoning queries)
    reasoning_path: RouterPath  # ZERO_SHOT | MEMORY_TRAVERSAL | CONTEXT_JUMP
    reasoning_entry_point: str | None

    # New: configuration decision
    config_path: ConfigPath
    config_node_id: str | None
    config_snapshot: dict | None  # full materialized config ready to load
    config_security_status: str  # 'approved' | 'approved_with_warnings' | 'unverified'
    config_approved_scopes: list[str]
    config_warnings: list[str]
    config_evolved: bool  # True if returned config is a mutation, not a stored one

    # Cost/quality prediction
    predicted_cost_usd: float
    predicted_steps: int
    confidence: float

class ConfigPath(Enum):
    LOADOUT_HIT       = "loadout_hit"        # exact-or-close stored config matched
    LOADOUT_EVOLVED   = "loadout_evolved"    # similar config + on-the-fly mutation
    LOADOUT_COMPOSED  = "loadout_composed"   # composed from component-level memory
    LOADOUT_COLDSTART = "loadout_coldstart"  # no relevant memory; default config
    LOADOUT_BLOCKED   = "loadout_blocked"    # closest matches all blocked by security
```

### Routing flow

1. Embed the incoming plan text using same encoder.
2. Search FAISS for ConfigurationNodes with similar plan_signature_embedding.
3. Filter by: `confidence > threshold`, `success_rate > threshold`, `security_status == 'approved'`, requested deployment scope ∈ `approved_scopes`.
4. Top candidate scoring (analogous to CTE's composite scoring):
   ```
   composite = sim_weight * embedding_sim
             + conf_weight * config.confidence
             + success_weight * config.success_rate
             + cost_weight * (1.0 / config.avg_cost_usd)
             + recency_weight * recency_factor(config.last_used_at)
   ```
5. Decision:
   - composite > high_threshold → `LOADOUT_HIT`
   - composite > medium_threshold → search for nearby configs in graph; if combinable, `LOADOUT_EVOLVED` (emit `EVOLVE_CONFIG` opcode and return new config_id without storing yet — store only after first successful execution)
   - composite > low_threshold → walk component-level edges (`COMPOSES_WITH`, `SUBSTITUTES_FOR`) to compose a config from pieces; `LOADOUT_COMPOSED`
   - all candidates security-blocked → `LOADOUT_BLOCKED` with reason
   - nothing matches → `LOADOUT_COLDSTART` returns the customer's default configuration

## 8. Storage schema additions

Three new tables (additive, follow CTE's migration pattern in `storage/migrations.py`).

```sql
-- Migration 003: ConfigurationNodes
CREATE TABLE configuration_nodes (
  id TEXT PRIMARY KEY,
  isa_version TEXT NOT NULL DEFAULT '2.0',
  plan_signature TEXT NOT NULL,
  plan_signature_embedding BLOB NOT NULL,  -- 768-dim float32
  domain TEXT NOT NULL,
  agent_refs_json TEXT NOT NULL,    -- list[AgentRef] serialized
  skill_refs_json TEXT NOT NULL,
  kb_slice_json TEXT NOT NULL,
  plans_executed INTEGER DEFAULT 0,
  success_rate REAL DEFAULT 0.0,
  avg_cost_usd REAL DEFAULT 0.0,
  avg_steps INTEGER DEFAULT 0,
  avg_continuity_score REAL DEFAULT 0.0,
  confidence REAL DEFAULT 0.5,
  fidelity REAL DEFAULT 1.0,
  version INTEGER DEFAULT 1,
  security_status TEXT DEFAULT 'unverified',  -- approved|approved_with_warnings|blocked|unverified
  approved_scopes_json TEXT DEFAULT '[]',
  security_warnings_json TEXT DEFAULT '[]',
  derived_from_json TEXT DEFAULT '[]',
  constraints_satisfied_json TEXT DEFAULT '[]',
  created_at TEXT NOT NULL,
  last_used_at TEXT,
  CHECK (success_rate >= 0.0 AND success_rate <= 1.0),
  CHECK (confidence >= 0.0 AND confidence <= 1.0)
);

CREATE INDEX idx_config_domain ON configuration_nodes(domain);
CREATE INDEX idx_config_security ON configuration_nodes(security_status);
CREATE INDEX idx_config_last_used ON configuration_nodes(last_used_at);

-- Migration 004: ConfigurationEdges
CREATE TABLE configuration_edges (
  id TEXT PRIMARY KEY,
  from_node_id TEXT NOT NULL,
  to_node_id TEXT NOT NULL,
  from_node_type TEXT NOT NULL,  -- 'config'|'parent'|'child' to allow cross-graph edges
  to_node_type TEXT NOT NULL,
  edge_type TEXT NOT NULL,
  weight REAL DEFAULT 1.0,
  created_in_dream_cycle TEXT,
  created_at TEXT NOT NULL
);

CREATE INDEX idx_cedge_from ON configuration_edges(from_node_id, edge_type);
CREATE INDEX idx_cedge_to ON configuration_edges(to_node_id, edge_type);

-- Migration 005: ComponentInvocations (for per-component learning)
CREATE TABLE component_invocations (
  id TEXT PRIMARY KEY,
  trace_id TEXT NOT NULL,
  config_node_id TEXT,  -- NULL if ad-hoc execution
  component_type TEXT NOT NULL,  -- 'agent'|'skill'
  component_path TEXT NOT NULL,
  invocation_index INTEGER NOT NULL,
  input_tokens INTEGER DEFAULT 0,
  output_tokens INTEGER DEFAULT 0,
  latency_ms INTEGER DEFAULT 0,
  inferred_contribution TEXT,  -- filled by dream phase
  content_hash TEXT NOT NULL,  -- detect drift in underlying markdown
  created_at TEXT NOT NULL
);

CREATE INDEX idx_invoc_trace ON component_invocations(trace_id);
CREATE INDEX idx_invoc_component ON component_invocations(component_path);
```

The FAISS index is shared with CTE's parent_nodes index; ConfigurationNode embeddings live in the same index with a `node_type=configuration` tag so filtered search works.

## 9. Concrete project layout for agent-loadout

```
agent-loadout/
├── pyproject.toml
├── README.md                    # short, points to ARCHITECTURE.md and benchmarks
├── ARCHITECTURE.md              # this document, embedded
├── BENCHMARK.md                 # CCB spec (Artifact 2)
├── DEMO_BIOENG.md               # Bioeng device viability demo (Artifact 3)
├── src/agent_loadout/
│   ├── __init__.py
│   ├── config.py                # AgentLoadoutConfig (similar shape to CTEConfig)
│   ├── models/
│   │   ├── __init__.py
│   │   ├── configuration.py     # ConfigurationNode, AgentRef, SkillRef, KBSlice
│   │   ├── execution_trace.py   # ExecutionTrace, ComponentInvocation
│   │   ├── edges.py             # ConfigurationEdge + edge type enum
│   │   └── decision.py          # LoadoutDecision, ConfigPath
│   ├── isa/
│   │   ├── __init__.py
│   │   ├── opcodes.py           # extends CTE opcodes with 0x30-0x3F group
│   │   └── parser.py            # thin wrapper over CTE parser, knows new opcodes
│   ├── vm/
│   │   ├── __init__.py
│   │   └── handlers.py          # handlers for the new opcodes; reuse CTE machine
│   ├── dream/
│   │   ├── __init__.py
│   │   ├── sws_extension.py     # MARK_COMPONENT, config-level constraints
│   │   ├── rem_extension.py     # BUILD_CONFIG, ATTACH_*, EVOLVE_CONFIG clustering
│   │   ├── consolidation_ext.py # MERGE_CONFIG, COMPOSES_WITH, SUBSTITUTES_FOR
│   │   ├── security_pass.py     # Phase 5 — the new pass; this is the moat
│   │   └── prompts.py           # ISA emission prompts for the new opcodes
│   ├── router/
│   │   ├── __init__.py
│   │   └── loadout_router.py    # LoadoutDecision; wraps CTE CognitiveRouter
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── migrations.py        # 003, 004, 005
│   │   └── config_store.py      # CRUD for ConfigurationNode/Edge/Invocation
│   ├── skillos_bridge/
│   │   ├── __init__.py
│   │   ├── reader.py            # parses SkillOS markdown agent/skill files
│   │   ├── writer.py            # writes new agents/skills back as markdown
│   │   ├── kb_slicer.py         # given KBSlice spec, materializes the markdown KB chunk
│   │   └── hashing.py           # content_hash for drift detection
│   ├── runtime/
│   │   ├── __init__.py
│   │   ├── plan_executor.py     # given a plan and a LoadoutDecision, executes
│   │   ├── trace_capture.py     # captures ExecutionTrace + ComponentInvocations
│   │   └── outcome_inference.py # from agent output, infer customer_outcome
│   ├── security/
│   │   ├── __init__.py
│   │   ├── checks/
│   │   │   ├── attack_surface.py
│   │   │   ├── consistency.py
│   │   │   ├── compliance.py    # plug-in checks per regulation (EEOC, GDPR, etc.)
│   │   │   └── functional.py
│   │   ├── registry.py          # register_check() API
│   │   └── reviewer_llm.py      # uses LLM (Opus or equivalent) to evaluate
│   ├── domain_adapters/
│   │   ├── __init__.py
│   │   ├── base.py              # LoadoutDomainAdapter protocol
│   │   ├── default.py
│   │   ├── recruiting.py        # candidate screening; EEOC-aware
│   │   └── competitive_intel.py # competitor analysis; public-data-aware
│   └── server/
│       ├── __init__.py
│       ├── app.py               # FastAPI; mirrors CTE server pattern
│       └── routes.py            # /loadout/query, /loadout/execute, /loadout/dream
├── tests/
│   ├── test_models.py
│   ├── test_isa_extension.py    # parser round-trip for new opcodes
│   ├── test_vm_handlers.py
│   ├── test_dream_phases.py
│   ├── test_security_pass.py
│   ├── test_router.py
│   ├── test_skillos_bridge.py
│   └── test_real_hypothesis.py  # end-to-end with real LLM, mirrors CTE's pattern
├── demos/
│   ├── recruiting_loadout_demo.py     # configuration consolidation in candidate screening
│   ├── competitive_intel_demo.py      # configuration consolidation in competitor analysis
│   ├── bioeng_device_viability_demo.py # the bioengineering "wow" demo (Artifact 3)
│   └── README.md
├── scripts/
│   └── export_loadout_jsonl.py  # for fine-tuning a "loadout selector" model later
└── examples/
    └── customer_skillos/         # example customer's SkillOS-format agents/skills/KB
        ├── agents/
        ├── skills/
        └── kb/
```

## 10. Recommended implementation order

If you have one focused workweek, build it in this order. Each step produces something runnable.

1. **Repo scaffolding** — `pyproject.toml`, dependencies (CTE as git dependency until we publish, FastAPI, pydantic, pyyaml), basic CI. ~2h.
2. **Models** — `src/agent_loadout/models/*` as plain dataclasses with full type hints. Test serialization round-trips. ~3h.
3. **Storage migrations** — write migrations 003-005, add to migration runner; verify idempotent. ~2h.
4. **SkillOS bridge reader** — given a SkillOS-format directory, parse agents and skills into `AgentRef`/`SkillRef` with content hashes. ~3h.
5. **ISA extension** — add opcodes 0x30-0x3F to opcode enum, extend parser to recognize them, add handlers (no real behavior yet, just emit logs). Test round-trips. ~3h.
6. **Configuration store + first dream extension** — implement `BUILD_CONFIG`, `ATTACH_*` handlers fully. Run a hand-crafted ISA program that builds one ConfigurationNode end-to-end. ~4h.
7. **Plan executor (minimal)** — given a plan + a config_snapshot, execute with Anthropic API + capture ExecutionTrace + ComponentInvocations. ~5h.
8. **REM extension** — clustering ExecutionTraces and emitting `BUILD_CONFIG`/`ATTACH_*` from real traces. This is when the engine starts learning. ~5h.
9. **Cognitive router extension** — `LoadoutDecision` and routing flow without security pass yet. ~4h.
10. **Security pass (Phase 5)** — start with consistency and attack-surface checks; compliance and functional come later. The recruiting domain forces compliance early because EEOC checks are a clear, well-known rubric. ~6h.
11. **Demo: recruiting loadout** — end-to-end demo where the engine learns configs for screening different role types (engineering, sales, clinical research, design). Demonstrates Learning Slope on a domain everyone understands. ~4h.
12. **Demo: competitive intel loadout** — end-to-end with subdomain variation (B2B SaaS vs consumer apps vs fintech). Demonstrates how the engine specializes loadouts per industry vertical. ~4h.
13. **Demo: bioeng device viability** — single-execution showcase (not a loadout learning demo; see Artifact 3). The "wow" demo. ~6h.

That is roughly 51 hours, distributed over 5-6 weeks at 10h/week. The order is chosen so that after step 7 you have a working data flow (trace → store → execute), after step 9 you have learning behavior (router returns learned configs), after step 10 you have the moat (security gating), after step 11/12 you have publishable evidence of Learning Slope, and after step 13 you have the visual that gets shared on social media.

## 11. What to defer explicitly

- **Multi-tenant isolation.** v0.1 is single-tenant (one customer's KB, agents, skills). Multi-tenant comes later with proper namespace separation in storage.
- **Distributed dream cycles.** v0.1 dreams synchronously in-process. Async/queued dream workers come when production load demands it.
- **Skill generation.** v0.1 selects from existing skills. *Generating new skill markdown* from learned patterns is a separate epic — interesting and powerful but not v0.1.
- **Agent generation.** Same as above. v0.1 picks from existing agents; generating new agents (the llmunix-marketplace pattern) comes after the consolidation/selection layer is solid.
- **Cross-customer learning.** Privacy-preserving consolidation across customers (federated dream cycles) is a v2 problem.

## 12. Honest constraints worth naming

This document is a design specification, not validated code. Three things will only be known after building:

1. Whether `plan_signature_embedding` similarity is a strong enough signal for clustering plans into useful families. If it isn't, we may need a different signature representation (structured plan trees, or LLM-summarized intent vectors).
2. Whether `EVOLVE_CONFIG` mutations actually outperform stored configs often enough to justify the complexity. If not, drop `LOADOUT_EVOLVED` from the router and keep only HIT/COMPOSED/COLDSTART.
3. Whether `SEC_CHECK` LLM-based evaluations are reliable enough to gate production deployment. They may need to be augmented with deterministic rule-based checks per check type. Likely yes for compliance (regex/keyword + LLM), no for attack-surface (LLM judgment necessary).

If any of these three turn out to be unreliable in early demos, simplify aggressively rather than adding more layers. The benchmark in Artifact 2 is designed to surface these failure modes.

---

## Appendix A — Why this is one engine, not two

A reasonable critique: "why not one project for memory, one for configuration?" Because consolidating memory of *what worked* is the same operation as consolidating memory of *what configuration produced what worked*. They share the dream pipeline, the ISA, the topological graph, the router. Splitting them would force duplicate infrastructure with shared concepts but separate codepaths. The leaner path is one engine that consolidates two related object types — trajectories and configurations — with edges between them.

## Appendix B — How to find a real-world design partner

The benchmark in Artifact 2 uses synthetic plan instances. The real validation is one real customer running agent-loadout on its actual plan stream over 30-90 days. Aim for one design partner per benchmark domain:

For **recruiting**, target a mid-stage company (50-500 employees) with an in-house talent team that already runs ~50+ candidate screenings per month and has expressed interest in AI-assisted screening. Common entry points: head of talent at a Series B/C startup, head of recruiting at a mid-cap consultancy, head of operations at a high-volume staffing agency. Offer: free engine + discounted future license in exchange for anonymized metrics and a co-authored case study. Avoid: enterprise customers in v0.1 (procurement cycle kills momentum).

For **competitive intelligence**, target a product/strategy team or a small VC firm (3-10 partners) that produces written competitive analyses regularly. Offer same structure. Avoid: strategy consultancies in v0.1 (their differentiation is their methodology; they will be slow to share metrics).

The design partner is for v0.2 of the benchmark, not v0.1. v0.1 ships with synthetic plans only; v0.2 adds the real-customer validation track. Don't block v0.1 on partner acquisition.
