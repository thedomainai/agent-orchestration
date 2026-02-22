# 03 Critical Evaluation: Tool-Agnostic Assessment

## Premise

This document evaluates the Claude Code Orchestra **not** as "Claude Code vs Codex vs Gemini" but in terms of **capability requirements**. A tool is selected because it satisfies a requirement; when a better tool emerges for that requirement, it should be replaceable.

---

## 1. Capability Requirements Taxonomy

The orchestra addresses these underlying capability needs:

| Requirement | Description | Current tool assignment |
|-------------|-------------|----------------------|
| **C1: Orchestration** | Task decomposition, delegation decisions, synthesis of results | Claude Code |
| **C2: Fast implementation** | Code writing, editing, file manipulation | Claude Code |
| **C3: Deep reasoning** | Architecture decisions, tradeoff analysis, root cause analysis | Codex CLI |
| **C4: Large-context processing** | Repository-wide analysis, multi-document research | Gemini CLI |
| **C5: Web research** | Finding current documentation, library evaluation | Gemini CLI |
| **C6: Multimodal processing** | PDF, video, audio, image analysis | Gemini CLI |
| **C7: Quality assurance** | Code review, implementation verification | Codex CLI / separate Claude session |
| **C8: Knowledge persistence** | Storing decisions, research, and context across sessions | Filesystem (.claude/docs/) |
| **C9: Workflow automation** | Triggering the right capability at the right time | Hooks (Python scripts) |

---

## 2. Structural Problems

### Problem 1: Tool identity is confused with capability identity

The template's rules say "consult Codex for design decisions." This conflates the **capability requirement** (C3: deep reasoning) with a **specific tool** (Codex CLI / gpt-5.2-codex).

**Why this matters**: If Claude's underlying model gains equivalent reasoning ability (or if a new tool like `o3-cli` appears with superior reasoning), the hardcoded rules, hooks, and skills all need manual updates. The system has no way to re-evaluate tool assignments.

**Better framing**: Rules should say "tasks requiring deep reasoning should be delegated to the strongest available reasoning engine." The mapping from "strongest reasoning engine" → "Codex CLI" should be a single configuration point, not scattered across 6 hooks, 2 rules, and multiple skills.

### Problem 2: Routing operates at the wrong abstraction level

The agent-router hook matches keywords to tools. This is two mistakes in one:

1. **Keywords are a poor proxy for intent** — "design" appears in design decisions, design files, design patterns, and UI design. Only some of these need deep reasoning.

2. **The router maps directly to tools instead of capabilities** — It should classify the input into a capability requirement (C1-C9), then a separate layer should map capabilities to tools.

**Proposed separation**:
```
Current:  user input → keyword match → tool suggestion
Proposed: user input → intent classification → capability requirement → tool selection
```

This two-stage routing allows the capability→tool mapping to change independently of the intent classification logic.

### Problem 3: No measurement, no learning

The template has no way to answer these questions:
- Did Codex's design review actually improve the implementation?
- Was Gemini's research more accurate than Claude Code's WebFetch would have been?
- Did the sub-agent summarization lose critical information?

Without answers, the system operates on faith. Over time, model capabilities shift, and the delegation rules drift from optimality with no correction signal.

**What's needed**: A lightweight feedback mechanism. At minimum:
- Log delegation decisions and their outcomes
- Periodically review: "Was this delegation valuable?"
- Use results to adjust routing thresholds

### Problem 4: The orchestrator is overloaded with configuration

The orchestrator loads 7 rules, 13 skills, and receives output from 6 hooks. Each of these consumes context tokens. The premise P3 ("context is the bottleneck") is undermined by the solution to P3.

**Quantitative concern**: A conservative estimate of orchestrator overhead:
- CLAUDE.md: ~2-3k tokens
- 7 rules: ~3-5k tokens
- 13 skills (definitions): ~5-8k tokens
- Hook outputs (per interaction): ~0.5-1k tokens
- Tool definitions: ~10-15k tokens (Claude Code built-in)

Total overhead: ~20-32k tokens out of ~70-100k effective context. That's **25-45% of context consumed by coordination infrastructure**, leaving 55-75% for actual work.

### Problem 5: Asymmetric value capture

| Agent output | Persisted? | Reusable? |
|-------------|-----------|-----------|
| Gemini research | Yes (.claude/docs/research/) | Yes, across sessions |
| Codex design review | No (sub-agent return value only) | No, lost after session |
| Codex debug analysis | No | No |
| Claude implementation | Yes (code files) | Yes (it's the code) |

Codex's reasoning output — which is precisely the high-value "deep reasoning" that justifies its inclusion — is the most ephemeral artifact in the system. This is backwards.

### Problem 6: No graceful degradation

If Codex CLI is unavailable:
- Hooks still suggest "consult Codex"
- Skills that invoke `codex exec` will fail
- No fallback to Claude Code's own reasoning (which may be adequate for the task)

If Gemini CLI is unavailable:
- Research tasks have no alternative path
- Claude Code's built-in WebSearch/WebFetch could serve as fallback but aren't configured to

**A resilient system needs**: capability-level fallback chains, not tool-level hardcoding.

### Problem 7: The fixed three-agent assumption limits evolution

The template cannot express:
- "For security analysis, use a specialized security agent"
- "For this specific library, use the agent that has fine-tuned knowledge"
- "For cost-sensitive tasks, use the cheapest adequate agent"

The architecture is structurally limited to three agents because the hooks, rules, and skills all encode this number.

---

## 3. What Should Be Preserved

Not everything needs changing. These elements represent genuine insights:

### Insight 1: Sub-agent context isolation
The Task tool pattern for context protection is sound and should be retained in any redesign. The principle: **heavy external processing should not consume orchestrator context.**

### Insight 2: Proactive delegation suggestions
Having the system suggest delegation rather than waiting for user commands is a genuine UX improvement. The implementation (keyword matching) is weak, but the principle is right.

### Insight 3: Shared knowledge base
A common knowledge repository accessible to all agents is necessary for consistency. The filesystem approach is primitive but functional.

### Insight 4: Workflow composition
The `/startproject` six-phase workflow demonstrates that multi-agent coordination can be packaged into reusable, higher-order operations. This is a powerful abstraction.

### Insight 5: Background execution
Running Codex/Gemini in the background while Claude Code continues working is a practical optimization that directly addresses latency concerns.

---

## 4. Improvement Proposals (Tool-Agnostic)

### Proposal A: Capability Registry

Replace hardcoded tool references with an indirection layer:

```yaml
# capability-registry.yaml
capabilities:
  deep-reasoning:
    primary: codex-cli
    fallback: claude-orchestrator  # use orchestrator's own model
    threshold: "architecture decisions, >3 file changes, root cause analysis"

  large-context-research:
    primary: gemini-cli
    fallback: claude-websearch  # WebSearch + WebFetch
    threshold: "multi-document research, repository-wide analysis"

  fast-implementation:
    primary: claude-orchestrator
    fallback: codex-cli  # can also write code
    threshold: "default for code changes"

  multimodal:
    primary: gemini-cli
    fallback: none  # no current alternative
    threshold: "pdf, video, audio, image input"
```

**Benefits**:
- Replacing a tool requires changing one line, not dozens of files
- Fallback chains provide graceful degradation
- New capabilities can be added without modifying routing logic
- Tool selection rationale is documented and auditable

### Proposal B: Intent-Based Routing (replacing keyword routing)

Replace the keyword-matching agent-router with a two-stage classifier:

**Stage 1: Capability classification** (can be keyword-based or LLM-based)
```
"How should I structure the auth module?" → C3 (deep reasoning)
"What does the langchain docs say about agents?" → C5 (web research)
"Fix the typo in README" → C2 (fast implementation, no delegation needed)
```

**Stage 2: Tool selection** (lookup from capability registry)
```
C3 → capability-registry[deep-reasoning].primary → codex-cli
C5 → capability-registry[large-context-research].primary → gemini-cli
C2 → capability-registry[fast-implementation].primary → no delegation
```

### Proposal C: Persist All High-Value Outputs

Every delegation result should be persisted, not just Gemini research:

```
.claude/docs/
├── research/          # Gemini outputs (already exists)
├── design-reviews/    # Codex design reasoning (NEW)
├── debug-analyses/    # Codex debug sessions (NEW)
└── qa-reviews/        # Quality assurance results (NEW)
```

This turns ephemeral reasoning into a knowledge base that compounds over time.

### Proposal D: Orchestrator Weight Budget

Explicitly track and limit the orchestrator's configuration overhead:

```
Context budget: 80k tokens (effective)
├── Infrastructure overhead target: ≤15k tokens (≤20%)
│   ├── Rules: ≤3k
│   ├── Active skills (loaded on demand, not all 13): ≤2k
│   ├── Hook outputs: ≤1k per interaction
│   └── Tool definitions: ~10k (not controllable)
└── Working context: ≥65k tokens (≥80%)
```

**Mechanism**: Skills should be lazy-loaded (loaded when invoked, not at session start). Rules should be tiered (always-on vs. context-triggered).

### Proposal E: Lightweight Feedback Loop

After each delegation, log:
```json
{
  "timestamp": "2026-01-28T14:30:00Z",
  "capability": "deep-reasoning",
  "tool": "codex-cli",
  "task_summary": "Auth module architecture decision",
  "delegation_useful": null,  // to be filled by user or orchestrator
  "alternative_considered": "claude-orchestrator own reasoning"
}
```

Periodically, the `/checkpointing` skill can analyze these logs and recommend adjustments to the capability registry.

---

## 5. Summary: What Changes and What Stays

| Element | Verdict | Action |
|---------|---------|--------|
| Sub-agent pattern | **Keep** | Core architectural strength |
| Proactive suggestions | **Keep principle, change implementation** | Replace keywords with intent→capability→tool pipeline |
| Shared knowledge base | **Keep and extend** | Persist Codex outputs alongside Gemini outputs |
| Fixed three-agent topology | **Replace** | Capability registry with pluggable tool assignments |
| Keyword routing | **Replace** | Intent-based routing via capability classification |
| Hardcoded tool references in rules/hooks | **Replace** | Indirect via capability registry |
| No measurement | **Add** | Feedback loop for delegation outcomes |
| No fallback | **Add** | Fallback chains in capability registry |
| Orchestrator overload | **Mitigate** | Lazy-load skills, set context budget |
| Workflow composition (/startproject) | **Keep and generalize** | Express workflows in terms of capabilities, not tools |
