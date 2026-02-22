# 02 Tradeoff Analysis: Claude Code Orchestra

## 1. Tradeoff Axes

Every design decision in the orchestra template sits on one or more of these axes. Each axis represents a genuine tension — there is no universally correct position.

| Axis | Pole A | Pole B |
|------|--------|--------|
| **T1: Specialization vs Generality** | Dedicated agent per capability | Single agent handles everything |
| **T2: Automation vs Control** | System decides when to delegate | User decides when to delegate |
| **T3: Context isolation vs Context richness** | Protect orchestrator context via sub-agents | Give orchestrator full information for better decisions |
| **T4: Stability vs Adaptability** | Hardcode tool choices for reliability | Abstract tool choices for future-proofing |
| **T5: Complexity vs Capability** | Simpler system, fewer failure modes | Richer system, more powerful workflows |
| **T6: Latency vs Quality** | Fast response, single agent | Slower response, multi-agent consensus |
| **T7: Proactive coordination vs Precision** | Suggest often, sometimes wrong | Suggest rarely, mostly right |

---

## 2. Design Decisions Evaluated Against Axes

### D1: Claude Code as sole orchestrator

**Position**: Claude Code is always the orchestrator. Codex and Gemini are always subordinates.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T1 | Specialization — orchestration is a dedicated role | If Claude Code's model is weaker at orchestration than alternatives, the ceiling is limited |
| T5 | Adds complexity — requires all routing, context management, and synthesis logic | Single point of failure; orchestrator quality bounds system quality |

**Core tension**: The orchestrator must understand all domains well enough to know when to delegate, yet the premise is that it lacks deep expertise in some domains. This is the **delegation paradox** — you need competence to recognize incompetence.

### D2: Keyword-based hook routing

**Position**: Simple string matching determines delegation suggestions.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T2 | Automation — system proposes delegation without user request | False positives waste time; false negatives miss valuable delegation |
| T7 | Proactive — triggers on keyword presence | "Fix the design.css layout" falsely suggests Codex for "design" |

**Core tension**: Keyword matching is fast and transparent but semantically shallow. The alternative (LLM-based intent classification) would be more accurate but adds latency and cost to every user input. The template chose speed over precision.

### D3: Sub-agent pattern for external CLI calls

**Position**: Codex and Gemini are invoked inside Claude Code sub-agents (Task tool), not directly by the orchestrator.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T3 | Context isolation — heavy outputs are absorbed by sub-agents | Orchestrator receives only summaries; may lose nuance critical for follow-up decisions |
| T6 | Quality — multi-step process (spawn → invoke → summarize → return) | Significant latency added per delegation |

**Core tension**: The sub-agent summarizes Codex/Gemini output before returning it to the orchestrator. This protects context but introduces **information loss**. If the orchestrator later needs a detail that was filtered out, the entire delegation must be repeated.

### D4: Skills-based approach over MCP

**Position**: External CLIs are called via Skills (bash commands in workflow definitions), not via MCP server protocol.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T4 | Stability — direct CLI calls avoid MCP intermediary | No structured input/output contract; changes in CLI syntax break the system silently |
| T5 | Reduced complexity — no MCP server to maintain | Loses MCP's standardized tool discovery, schema validation, and error reporting |

**Core tension**: MCP provides protocol-level guarantees (typed inputs, structured outputs, error codes) at the cost of an additional dependency layer. Skills provide simplicity at the cost of fragility. The template chose the right tradeoff for 2026-Q1 (MCP for CLI agents is immature), but this may invert as MCP matures.

### D5: Three-agent fixed topology

**Position**: Exactly three agents with hardcoded roles.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T1 | Specialization — each agent has a fixed role | Cannot scale to N agents; cannot demote/promote agents as capabilities change |
| T4 | Stability — roles are clear and predictable | If a fourth valuable CLI emerges, architecture requires significant rework |

**Core tension**: Fixed topology makes the system easy to understand and configure, but it encodes a specific view of the capability landscape. The cost of adding an agent is O(hooks + rules + skills + context-loaders), not O(1).

### D6: Shared knowledge base via filesystem

**Position**: `.claude/docs/` is the single source of truth, read by all agents via context-loader.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T3 | Context richness — all agents can access full knowledge | No access control; no versioning; no conflict resolution if two agents write simultaneously |
| T4 | Stability — filesystem is universal and reliable | No notification mechanism; agents read stale data if the knowledge base is updated mid-task |

**Core tension**: The filesystem is the lowest-common-denominator for inter-agent communication. It works universally but provides no consistency guarantees. In a concurrent multi-agent scenario (parallel sub-agents), write conflicts are possible though unlikely.

### D7: English for inter-agent communication, Japanese for user

**Position**: Codex receives English prompts; user sees Japanese responses.

| Axis | Position taken | Cost paid |
|------|---------------|-----------|
| T6 | Quality — English prompts may improve model reasoning | Translation step adds latency and potential meaning drift |
| T5 | Complexity — requires language-switching logic | Bilingual context mixing may confuse the orchestrator's own reasoning |

**Core tension**: This is an empirically testable claim (does English improve Codex reasoning?) but no measurement is provided. The cost is real (translation overhead, potential meaning loss) while the benefit is assumed.

---

## 3. Tradeoff Interaction Map

Some tradeoffs compound each other:

```
D1 (sole orchestrator) + D3 (sub-agent isolation)
  → The orchestrator makes delegation decisions with incomplete information
  → Because sub-agents filter what the orchestrator sees (D3)
  → But the orchestrator needs complete information to delegate well (D1)
  → COMPOUNDING EFFECT: delegation quality degrades over long sessions

D2 (keyword routing) + D5 (fixed topology)
  → Routing keywords are hardcoded per agent
  → Adding an agent requires new keyword sets
  → Keyword overlap between agents creates ambiguity
  → COMPOUNDING EFFECT: routing accuracy decreases as agent count grows

D4 (Skills over MCP) + D6 (filesystem knowledge)
  → No structured protocol for CLI communication
  → No structured protocol for knowledge synchronization
  → Both rely on conventions rather than contracts
  → COMPOUNDING EFFECT: system fragility increases multiplicatively
```

---

## 4. What the Template Gets Right

Despite the tensions, several decisions are well-calibrated for the current moment:

1. **Sub-agent pattern (D3)** — Context protection is genuinely the highest-priority concern for Claude Code today. The information loss is a real cost, but context exhaustion is a harder failure mode.

2. **Skills over MCP (D4)** — MCP for CLI agents is genuinely unstable in 2026-Q1. Pragmatic choice.

3. **Proactive hooks (D2)** — Even with false positives, the cost of a wrong suggestion (user ignores it) is much lower than the cost of a missed delegation (suboptimal output). The asymmetry favors recall over precision.

4. **Knowledge persistence (D6)** — Writing Gemini research to disk is a simple but effective way to amortize research cost across sessions.

---

## 5. What the Template Gets Wrong (or Leaves Unresolved)

1. **No feedback loop** — There is no mechanism to measure whether delegation improved outcomes. Without measurement, the system cannot self-correct.

2. **Asymmetric persistence** — Gemini outputs are persisted; Codex outputs are not. Design review reasoning is as valuable as research results.

3. **No graceful degradation** — If Codex CLI is unavailable (API key expired, service down), the system has no fallback. The hooks will still suggest delegation to a broken tool.

4. **Orchestrator overload** — 7 rules + 13 skills + 6 hooks loaded into the orchestrator's system prompt may consume a significant portion of the context budget, undermining premise P3 (context is the bottleneck).

5. **No cost model** — Three-agent delegation multiplies API costs. No guidance on when the quality improvement justifies the cost.
