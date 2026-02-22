# 04 Orchestration Redesign: Evolutionary Layered Architecture

## 0. Design Intent

The Claude Code Orchestra template is a sound first-generation design. This document does not patch it — it derives a **next-generation architecture** from first principles, structured in three layers:

1. **Layer 1 — Invariant Theory**: The logic of orchestration that holds regardless of which tools exist.
2. **Layer 2 — Practical Realization**: A concrete binding to current SOTA tools that validates the theory.
3. **Layer 3 — Self-Evolutionary Engine**: A meta-layer that observes the system's own execution and automatically refines its configuration.

The key departure from CCO: this architecture **treats its own configuration as mutable state**, not as static files written by a human.

---

# Layer 1: Invariant Theory

## 1.1 The Five Axioms of Agent Orchestration

These hold for any multi-agent system, regardless of tool landscape.

### Axiom 1: Capability Primacy

> Delegation decisions must be expressed in terms of **capability requirements**, never in terms of tool names.

A task requires "deep reasoning" or "large-context analysis." That a specific tool currently satisfies this requirement is a contingent fact, not an architectural invariant. The moment you write `if "design" in prompt: use codex`, you have fused a permanent rule to a temporary tool.

**Formal expression**:
```
delegate(task) = resolve(classify(task))
  where classify: Task → Capability
        resolve:  Capability → Tool    (mutable mapping)
```

### Axiom 2: Observability Before Optimization

> A system that cannot measure its delegation outcomes cannot improve them.

Every delegation is a hypothesis: "Tool X will produce better results for Capability Y than the orchestrator alone." Without observation, this hypothesis is never tested. Optimization without measurement is superstition.

**Formal expression**:
```
For every delegation event d:
  record(d.task, d.capability, d.tool, d.outcome, d.cost, d.latency)
```

### Axiom 3: Graceful Degradation

> The removal of any single non-orchestrator agent must not break the system. It must only reduce quality.

If Codex CLI disappears tomorrow, the system should fall back to the orchestrator's own reasoning (or another tool) — with lower quality, but without failure. An architecture that crashes when an optional component is unavailable has confused "enhancement" with "dependency."

**Formal expression**:
```
For every capability c:
  |resolve_chain(c)| ≥ 2    (at least one fallback exists)
  resolve_chain(c)[-1] = orchestrator    (orchestrator is always the last resort)
```

### Axiom 4: Context as Currency

> Every token loaded into the orchestrator's context must justify its presence by enabling a decision that would otherwise be impossible.

Rules, skills, hook outputs, and delegation results all compete for the same finite budget. Configuration that "might be useful" is not free — it displaces information that is "currently needed."

**Formal expression**:
```
context_budget = effective_window - tool_definitions
working_context = context_budget - infrastructure_overhead
infrastructure_overhead ≤ 0.20 × context_budget    (hard ceiling)
```

### Axiom 5: Architecture as Data

> The system's configuration (capability mappings, routing rules, fallback chains) must be **readable, writable, and revisable** by the system itself.

A human writes the initial configuration. The system observes its own performance and proposes (or applies) revisions. This is the condition for self-evolution.

**Formal expression**:
```
config ∈ State    (not hardcoded, not scattered across files)
evolve: (config, execution_traces) → config'
```

---

## 1.2 Architectural Invariants (derived from axioms)

| Invariant | Derived from | Statement |
|-----------|-------------|-----------|
| **I1: Indirection layer** | Axiom 1 | A capability registry mediates between routing logic and tool selection |
| **I2: Execution trace log** | Axiom 2 | Every delegation event is logged with inputs, outputs, cost, and outcome |
| **I3: Fallback chains** | Axiom 3 | Every capability maps to an ordered list of tools, ending with the orchestrator |
| **I4: Context budget** | Axiom 4 | Infrastructure overhead has an explicit ceiling; skills are lazy-loaded |
| **I5: Mutable config** | Axiom 5 | Configuration is a structured data file, not prose scattered in markdown |
| **I6: Separation of classification and resolution** | Axiom 1 | Intent→Capability is independent of Capability→Tool |
| **I7: Symmetric persistence** | Axiom 2 | All delegation outputs are persisted, not just some |

---

## 1.3 The Orchestration Pipeline (tool-agnostic)

```
┌─────────────────────────────────────────────────────────────────┐
│                     ORCHESTRATION PIPELINE                       │
│                                                                  │
│  ┌──────────┐   ┌──────────────┐   ┌──────────────┐            │
│  │  CLASSIFY │──▶│   RESOLVE    │──▶│   EXECUTE    │            │
│  │  (intent  │   │  (capability │   │  (tool       │            │
│  │   → cap.) │   │   → tool)    │   │   invocation)│            │
│  └──────────┘   └──────┬───────┘   └──────┬───────┘            │
│                         │                   │                    │
│                  ┌──────▼───────┐   ┌──────▼───────┐            │
│                  │  CAPABILITY  │   │   EXECUTE    │            │
│                  │  REGISTRY    │   │   CONTEXT    │            │
│                  │  (mutable)   │   │  (sub-agent) │            │
│                  └──────────────┘   └──────┬───────┘            │
│                                            │                    │
│  ┌──────────┐   ┌──────────────┐   ┌──────▼───────┐            │
│  │ PERSIST  │◀──│  SYNTHESIZE  │◀──│   RESULT     │            │
│  │ (trace + │   │  (summarize  │   │  (raw output)│            │
│  │  output) │   │   for orch.) │   │              │            │
│  └────┬─────┘   └──────────────┘   └──────────────┘            │
│       │                                                          │
│  ┌────▼─────────────────────────────────────────────┐           │
│  │              EVOLUTION ENGINE                     │           │
│  │  (analyzes traces, proposes config changes)       │           │
│  └──────────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

**Pipeline stages**:

| Stage | Input | Output | Invariant |
|-------|-------|--------|-----------|
| **Classify** | User task / hook trigger | Capability requirement (C1-Cn) | I6 |
| **Resolve** | Capability requirement | Ordered tool list from registry | I1, I3 |
| **Execute** | Tool + task | Raw result (in sub-agent context) | I4 |
| **Synthesize** | Raw result | Summary for orchestrator | I4 |
| **Persist** | Trace + output + summary | Durable storage | I2, I7 |
| **Evolve** | Accumulated traces | Config revision proposals | I5 |

---

# Layer 2: Practical Realization

## 2.1 Capability Registry (concrete)

The registry is a single structured file — the **only place** where tool names appear in binding decisions.

```yaml
# .claude/orchestration/capability-registry.yaml
#
# This file is the SOLE source of truth for capability-to-tool mappings.
# It is both human-editable and machine-revisable (by the evolution engine).

version: 2
last_evolved: "2026-02-04T00:00:00Z"

capabilities:

  deep-reasoning:
    description: "Architecture decisions, tradeoff analysis, root cause debugging, code review"
    resolve_chain:
      - tool: codex-cli
        config:
          command: 'codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "{prompt}" 2>/dev/null'
          mode: background
          language: english
        rationale: "GPT-5.2-codex shows strongest performance on multi-step reasoning benchmarks as of 2026-01"
        confidence: 0.75  # subjective, refined by evolution engine
      - tool: orchestrator
        config:
          instruction: "Use extended thinking (ultrathink) for own reasoning"
        rationale: "Fallback — orchestrator can reason, just with less depth"
        confidence: 0.55

  large-context-research:
    description: "Multi-document research, repository-wide analysis, library evaluation"
    resolve_chain:
      - tool: gemini-cli
        config:
          command: 'gemini -p "{prompt}" 2>/dev/null'
          mode: background
          language: english
        rationale: "1M token context window handles full repositories and multi-doc research"
        confidence: 0.80
      - tool: orchestrator-websearch
        config:
          instruction: "Use WebSearch + WebFetch, limit to 3 fetches to protect context"
        rationale: "Fallback — less thorough but functional"
        confidence: 0.45

  multimodal-processing:
    description: "PDF extraction, video/audio analysis, image understanding"
    resolve_chain:
      - tool: gemini-cli
        config:
          command: 'gemini -p "{prompt}" < {file_path} 2>/dev/null'
          mode: background
        rationale: "Native multimodal support for all file types"
        confidence: 0.85
      - tool: orchestrator
        config:
          instruction: "Read tool supports images and PDFs natively"
        rationale: "Partial fallback — images and PDFs only, no video/audio"
        confidence: 0.40

  fast-implementation:
    description: "Code writing, editing, file manipulation, standard dev tasks"
    resolve_chain:
      - tool: orchestrator
        config:
          instruction: "Direct implementation — this is the orchestrator's primary strength"
        rationale: "Lowest latency, direct file access, full tool suite"
        confidence: 0.90
    # No fallback needed — orchestrator IS the implementation agent

  quality-assurance:
    description: "Code review, implementation verification, test adequacy analysis"
    resolve_chain:
      - tool: codex-cli
        config:
          command: 'codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "{prompt}" 2>/dev/null'
          mode: background
        rationale: "Independent model provides genuine second opinion"
        confidence: 0.70
      - tool: separate-orchestrator-session
        config:
          command: 'echo "{diff}" | claude -p "Review this implementation: {prompt}"'
          mode: background
        rationale: "Fresh Claude session without implementation bias"
        confidence: 0.65
      - tool: orchestrator
        config:
          instruction: "Self-review with explicit adversarial prompt"
        rationale: "Last resort — same-session review has implementation bias"
        confidence: 0.35

# ----- Evolution metadata -----
evolution:
  trace_log: ".claude/orchestration/traces.jsonl"
  review_interval: "weekly"  # or after N delegation events
  auto_apply: false  # proposals require human approval until trust is established
```

**Key properties**:
- Tool names appear **only** in `resolve_chain` entries
- Each entry has a `rationale` (why this tool, auditable) and `confidence` (evolvable)
- Fallback chains satisfy Axiom 3
- The orchestrator is always the terminal fallback

## 2.2 Intent Classifier (replacing keyword router)

The classifier maps user intent to capability requirements. Two implementations, selectable by complexity:

### Lightweight (rule-based, low cost)

```python
# .claude/orchestration/classifier.py
"""
Intent classifier: maps user input to capability requirements.
This module knows NOTHING about tools — only capabilities.
"""

CAPABILITY_SIGNALS = {
    "deep-reasoning": {
        "patterns": [
            r"\b(architect|design|structure|tradeoff|trade-off)\b",
            r"\b(why.*(fail|broken|error|bug))",
            r"\b(which.*(approach|pattern|better))",
            r"\b(review|refactor|improve)\b.*\b(code|implementation|architecture)\b",
        ],
        "context_signals": [
            "file_count_changed > 3",      # large change = review needed
            "plan_phase_active",            # during planning = reasoning needed
        ],
    },
    "large-context-research": {
        "patterns": [
            r"\b(research|investigate|survey|compare.*libraries)\b",
            r"\b(documentation|docs|latest.*version)\b",
            r"\b(how.*does.*work)\b.*\b(library|framework|tool)\b",
        ],
        "context_signals": [
            "repository_wide_analysis",
            "unknown_library_referenced",
        ],
    },
    "multimodal-processing": {
        "patterns": [
            r"\.(pdf|mp4|mp3|wav|png|jpg|jpeg|gif)\b",
            r"\b(video|audio|image|pdf|screenshot|diagram)\b",
        ],
    },
    "quality-assurance": {
        "patterns": [
            r"\b(review|check|verify|validate)\b.*\b(implementation|code|changes)\b",
        ],
        "context_signals": [
            "implementation_just_completed",
            "test_failures_detected",
        ],
    },
}
```

### Heavyweight (LLM-based, higher cost, higher accuracy)

```python
# Alternative: Use the orchestrator's own reasoning for classification.
# Cost: ~500 tokens per classification. Benefit: semantic understanding.
#
# Triggered only when rule-based classifier returns low confidence.

CLASSIFICATION_PROMPT = """
Classify this task into exactly one capability requirement:
- deep-reasoning: architecture decisions, debugging, tradeoff analysis
- large-context-research: multi-document research, library evaluation
- multimodal-processing: PDF/video/audio/image analysis
- fast-implementation: code changes, file edits, standard tasks
- quality-assurance: code review, verification

Task: {user_input}
Context: {recent_actions_summary}

Return ONLY the capability name, or "fast-implementation" if unsure.
"""
```

## 2.3 Execution Trace Schema

Every delegation event produces a trace record:

```jsonc
// .claude/orchestration/traces.jsonl (append-only)
{
  "id": "tr_20260204_001",
  "timestamp": "2026-02-04T10:30:00Z",
  "session_id": "sess_abc123",

  // Classification
  "user_input_summary": "How should I structure the auth module?",
  "classified_capability": "deep-reasoning",
  "classification_method": "rule-based",  // or "llm-based"
  "classification_confidence": 0.82,

  // Resolution
  "resolved_tool": "codex-cli",
  "fallback_used": false,
  "resolve_chain_position": 0,  // 0 = primary

  // Execution
  "prompt_sent": "Analyze authentication module architecture...",
  "execution_mode": "background",
  "latency_ms": 45000,
  "output_tokens_raw": 3200,
  "output_tokens_summarized": 800,
  "error": null,

  // Outcome (filled later, by evolution engine or human)
  "outcome": {
    "delegation_useful": true,    // null until evaluated
    "output_used_in_decision": true,
    "would_orchestrator_suffice": false,  // key question
    "user_satisfaction_signal": null  // inferred from user's next action
  },

  // Cost
  "estimated_cost_usd": 0.12,
  "context_tokens_consumed": 800  // in orchestrator, after summarization
}
```

## 2.4 Persistence Layer (symmetric)

```
.claude/orchestration/
├── capability-registry.yaml      # THE config (Axiom 5)
├── classifier.py                 # Intent → Capability
├── traces.jsonl                  # Execution traces (Axiom 2)
├── evolution/
│   ├── proposals/                # Pending config change proposals
│   │   └── 2026-02-04_001.yaml  # "Increase codex confidence for QA"
│   └── history/                  # Applied changes log
│       └── 2026-01-28_001.yaml  # Past evolution events
│
├── knowledge/                    # ALL delegation outputs (Axiom I7)
│   ├── research/                 # Large-context research outputs
│   │   └── {topic}_{date}.md
│   ├── reasoning/                # Deep reasoning outputs (NEW)
│   │   └── {topic}_{date}.md
│   ├── reviews/                  # QA review outputs (NEW)
│   │   └── {scope}_{date}.md
│   └── index.md                  # Auto-generated index of all knowledge
```

**Difference from CCO**: Codex reasoning outputs are now persisted alongside Gemini research. The `knowledge/` directory replaces the asymmetric `docs/research/` + ephemeral Codex pattern.

## 2.5 Context Budget Enforcement

```yaml
# .claude/orchestration/context-budget.yaml
budget:
  effective_window: 80000  # tokens (conservative estimate)

  infrastructure:
    ceiling_ratio: 0.20  # max 20% for infrastructure
    ceiling_tokens: 16000

    allocation:
      rules_always_on: 3000       # core rules only
      rules_contextual: 0         # loaded on demand via paths: frontmatter
      capability_registry: 500    # lightweight summary, not full file
      active_skill: 1500          # only ONE skill loaded at a time
      hook_outputs: 500           # per interaction
      tool_definitions: 10000     # Claude Code built-in (not controllable)

  working:
    minimum_ratio: 0.80
    minimum_tokens: 64000

  enforcement: "soft"  # warn when approaching ceiling; hard-block not feasible
```

**Mechanism**: Skills are lazy-loaded. The orchestrator loads the skill definition only when the skill is invoked, not at session start. After the skill completes, its definition is no longer actively held.

---

# Layer 3: Self-Evolutionary Engine

## 3.1 What Evolves

The evolution engine operates on the **capability registry** — the single structured config file. It can propose changes to:

| Evolvable element | Example change |
|-------------------|---------------|
| **resolve_chain order** | Promote fallback tool to primary if it outperforms |
| **confidence scores** | Increase/decrease based on observed outcomes |
| **tool configurations** | Adjust model parameters, prompt templates |
| **capability definitions** | Split a capability that has become too broad |
| **routing thresholds** | Adjust when delegation triggers vs. orchestrator handles directly |
| **new capabilities** | Propose a new capability category observed in traces |

What it does **not** evolve (human-only decisions):
- Adding or removing tools (requires installation)
- Changing axioms or invariants
- Overriding explicit user preferences

## 3.2 Evolution Cycle

```
┌──────────────────────────────────────────────────────────────┐
│                    EVOLUTION CYCLE                            │
│                                                               │
│  ┌──────────┐                                                │
│  │  COLLECT  │  Accumulate execution traces                  │
│  │  traces   │  Minimum: 20 delegation events per capability │
│  └────┬─────┘                                                │
│       │                                                       │
│  ┌────▼─────┐                                                │
│  │ ANALYZE  │  Statistical analysis of traces:               │
│  │ patterns │  - Success rate per tool per capability        │
│  │          │  - Latency distributions                       │
│  │          │  - Cost per delegation                         │
│  │          │  - Fallback frequency                          │
│  │          │  - "Would orchestrator suffice?" rate          │
│  └────┬─────┘                                                │
│       │                                                       │
│  ┌────▼─────┐                                                │
│  │ GENERATE │  Produce config change proposals:              │
│  │ proposal │  - Written to evolution/proposals/             │
│  │          │  - Each proposal has rationale + evidence      │
│  │          │  - Includes rollback instructions              │
│  └────┬─────┘                                                │
│       │                                                       │
│  ┌────▼─────┐                                                │
│  │  REVIEW  │  Human reviews proposal                        │
│  │  (human) │  Options: approve / reject / modify            │
│  │          │  (auto_apply: true skips this in mature phase) │
│  └────┬─────┘                                                │
│       │                                                       │
│  ┌────▼─────┐                                                │
│  │  APPLY   │  Update capability-registry.yaml               │
│  │  change  │  Log change to evolution/history/              │
│  │          │  Reset relevant trace counters                 │
│  └────┬─────┘                                                │
│       │                                                       │
│  ┌────▼─────┐                                                │
│  │ OBSERVE  │  Monitor post-change performance               │
│  │ impact   │  Compare pre/post metrics                      │
│  │          │  Auto-rollback if degradation detected          │
│  └──────────┘                                                │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

## 3.3 Analysis Patterns

The evolution engine looks for these signals in the trace data:

### Signal 1: Unnecessary delegation
```
IF   traces.where(capability=X, delegation_useful=false).rate > 0.40
THEN propose: raise delegation threshold for capability X
     meaning: "The orchestrator can handle 40%+ of these tasks itself.
               Only delegate the harder ones."
```

### Signal 2: Primary tool underperformance
```
IF   traces.where(capability=X, tool=primary).success_rate
     < traces.where(capability=X, tool=fallback).success_rate
THEN propose: swap primary and fallback in resolve_chain for X
     meaning: "The fallback tool is actually better. Promote it."
```

### Signal 3: Capability too broad
```
IF   traces.where(capability=X).success_rate has bimodal distribution
     (some tasks succeed reliably, others fail reliably)
THEN propose: split capability X into X1 and X2
     meaning: "This capability covers two different things that need
               different tools."
```

### Signal 4: New capability emerging
```
IF   traces.where(classified_capability="fast-implementation",
                   delegation_useful=true).count is increasing
AND  these traces share a common pattern (e.g., all involve testing)
THEN propose: create new capability "test-analysis" with its own resolve_chain
     meaning: "A subset of 'fast-implementation' tasks actually benefit
               from delegation. They deserve their own capability category."
```

### Signal 5: Cost-quality imbalance
```
IF   traces.where(capability=X, tool=primary).avg_cost > threshold
AND  traces.where(capability=X, tool=fallback).success_rate > 0.80
THEN propose: use fallback as primary for cost-sensitive contexts
     meaning: "The primary tool is expensive and the fallback is almost
               as good. Use the cheaper option by default."
```

## 3.4 Evolution Proposal Format

```yaml
# .claude/orchestration/evolution/proposals/2026-02-04_001.yaml
proposal:
  id: "evo_20260204_001"
  generated: "2026-02-04T15:00:00Z"
  trigger: "signal_1_unnecessary_delegation"

  summary: "Reduce deep-reasoning delegation — orchestrator handles 45% of cases adequately"

  evidence:
    traces_analyzed: 47
    period: "2026-01-15 to 2026-02-04"
    key_metrics:
      delegation_useful_rate: 0.55
      orchestrator_would_suffice_rate: 0.45
      avg_delegation_latency_ms: 38000
      avg_delegation_cost_usd: 0.11

  change:
    file: "capability-registry.yaml"
    path: "capabilities.deep-reasoning"
    action: "add_routing_filter"
    detail: |
      Add pre-delegation check: only delegate deep-reasoning tasks
      when complexity indicators are present:
      - file_count > 3
      - involves API design
      - explicit user request for second opinion
      Otherwise, use orchestrator with extended thinking.

  expected_impact:
    delegation_reduction: "~40%"
    cost_savings: "~$2.00/week"
    quality_risk: "Low — filtered tasks had 89% orchestrator-suffice rate"

  rollback:
    instruction: "Remove routing_filter from deep-reasoning capability"
    auto_rollback_trigger: "delegation_useful_rate drops below 0.50 in next 20 traces"

  status: "pending_review"  # pending_review | approved | rejected | applied | rolled_back
```

## 3.5 Trust Gradient

The evolution engine has a trust level that determines its autonomy:

| Trust Level | Trigger | Engine Autonomy |
|-------------|---------|-----------------|
| **Level 0: Manual** | Initial deployment | Proposals require human approval for all changes |
| **Level 1: Suggest** | After 5 approved proposals with no rollbacks | Engine can adjust confidence scores autonomously; structural changes need approval |
| **Level 2: Semi-auto** | After 20 approved proposals, <10% rollback rate | Engine can reorder resolve_chains autonomously; new capabilities need approval |
| **Level 3: Autonomous** | After 50 approved proposals, <5% rollback rate | Engine can make all changes autonomously; human is notified, not asked |

**Invariant**: Auto-rollback is always active regardless of trust level. If a change degrades performance beyond the rollback trigger threshold, it is reverted automatically.

---

# Synthesis: How the Three Layers Interact

```
┌─ Layer 1: Theory ──────────────────────────────────────────────┐
│  Axioms define WHAT must be true:                              │
│  - Capability primacy                                          │
│  - Observability                                               │
│  - Graceful degradation                                        │
│  - Context as currency                                          │
│  - Architecture as data                                         │
│                                                                 │
│  These NEVER change. They are the constitution.                │
└────────────────────────────┬────────────────────────────────────┘
                             │ constrains
┌─ Layer 2: Practice ────────▼───────────────────────────────────┐
│  Concrete config embodies the axioms:                          │
│  - capability-registry.yaml (Axioms 1, 3, 5)                  │
│  - classifier.py (Axiom 1)                                     │
│  - traces.jsonl (Axiom 2)                                      │
│  - context-budget.yaml (Axiom 4)                               │
│  - knowledge/ directory (Axiom 2)                              │
│                                                                 │
│  These change when tools change. They are legislation.         │
└────────────────────────────┬────────────────────────────────────┘
                             │ observed & revised by
┌─ Layer 3: Evolution ───────▼───────────────────────────────────┐
│  Meta-layer refines Layer 2 based on evidence:                 │
│  - Analyzes execution traces                                   │
│  - Generates config change proposals                           │
│  - Applies changes (with appropriate trust level)              │
│  - Auto-rollbacks on degradation                               │
│                                                                 │
│  This is the judiciary — it interprets the constitution        │
│  and amends legislation based on observed reality.             │
└────────────────────────────────────────────────────────────────┘
```

---

# Migration Path from CCO

For teams currently using Claude Code Orchestra, the migration is incremental:

| Phase | Change | Effort | Risk |
|-------|--------|--------|------|
| **Phase 0** | Add execution trace logging to existing hooks | Low | None — purely additive |
| **Phase 1** | Create `capability-registry.yaml` from existing rules/hooks | Medium | Low — registry is initially a mirror of current behavior |
| **Phase 2** | Refactor hooks to read from registry instead of hardcoding tool names | Medium | Low — behavior unchanged, indirection added |
| **Phase 3** | Add symmetric persistence (Codex outputs saved to `knowledge/reasoning/`) | Low | None — purely additive |
| **Phase 4** | Implement evolution engine as a `/evolve` skill | High | Medium — requires trace accumulation period |
| **Phase 5** | Gradually increase trust level as proposals prove reliable | Ongoing | Managed by trust gradient |

**Key principle**: At no point does the system break during migration. Each phase adds capability without removing existing functionality.

---

# Open Questions (for future resolution)

1. **Outcome measurement**: How does the system determine `delegation_useful`? Options:
   - User explicit feedback ("Was this helpful?") — high signal, low coverage
   - Implicit signals (user accepted/rejected the delegation output) — medium signal, high coverage
   - Orchestrator self-assessment ("Did this change my decision?") — lower signal, full coverage
   - Likely answer: a combination of all three, weighted by reliability

2. **Cross-session evolution**: Should trace analysis span sessions? A single session may not have enough data. But cross-session analysis requires persistent session identity.

3. **Multi-user evolution**: If multiple developers use the same repository, should the evolution engine learn per-user preferences or converge on shared optima?

4. **Evolution engine tooling**: The evolution engine itself requires reasoning about data. Should it use the orchestrator's own capabilities, or delegate to a "deep-reasoning" tool? (This is meta-delegation — the system using itself to improve itself.)

5. **Cold start**: A new project has no traces. The initial capability registry is based on general priors (like CCO's current assumptions). How quickly can the system converge to project-specific optima?
