# 01 Structural Analysis: Claude Code Orchestra

## 1. What This Document Does

Claude Code Orchestra (CCO) is a template that positions Claude Code as an orchestrator, delegating to Codex CLI (deep reasoning) and Gemini CLI (research/large context). This document decomposes the architecture into its premises, dependencies, and implicit assumptions.

---

## 2. Architectural Premises

The system rests on five explicit premises:

| # | Premise | Statement |
|---|---------|-----------|
| P1 | **Capability asymmetry** | Each CLI agent has distinct strengths and weaknesses that are complementary |
| P2 | **Single-interface benefit** | Users should interact with only one agent; coordination should be hidden |
| P3 | **Context is the bottleneck** | The orchestrator's context window is a scarce resource that must be protected |
| P4 | **Proactive coordination > reactive** | Automatic suggestions for delegation are better than manual invocation |
| P5 | **Knowledge must be shared** | All agents should access the same knowledge base to maintain consistency |

---

## 3. Component Dependency Map

```
User
 │
 ▼
┌──────────────────────────────────────────────────────┐
│  Claude Code (Orchestrator)                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐ │
│  │ CLAUDE.md   │  │ Rules (7)  │  │ Skills (13)    │ │
│  │ (context)   │  │ (behavior) │  │ (workflows)    │ │
│  └────────────┘  └────────────┘  └────────────────┘ │
│  ┌────────────┐  ┌────────────┐  ┌────────────────┐ │
│  │ Hooks (6)   │  │ Agents     │  │ Docs/Logs      │ │
│  │ (routing)   │  │ (sub-agent)│  │ (knowledge)    │ │
│  └──────┬─────┘  └──────┬─────┘  └───────┬────────┘ │
└─────────┼───────────────┼─────────────────┼──────────┘
          │               │                 │
  ┌───────▼───────┐ ┌────▼─────┐   ┌───────▼────────┐
  │ Trigger        │ │ Task tool│   │ Shared knowledge│
  │ detection      │ │ (spawn)  │   │ .claude/docs/   │
  └───────┬───────┘ └────┬─────┘   └───────┬────────┘
          │               │                 │
     ┌────▼────┐    ┌─────▼──────┐   ┌──────▼───────┐
     │ Suggest  │    │ Sub-agent  │   │ context-     │
     │ delegate │    │ process    │   │ loader skill │
     └─────────┘    └─────┬──────┘   └──────────────┘
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ Codex CLI│ │Gemini CLI│ │ Claude   │
        │ (bash)   │ │ (bash)   │ │ sub-agent│
        └──────────┘ └──────────┘ └──────────┘
```

### Dependency Inventory

| Component | Depends On | Depended By |
|-----------|-----------|-------------|
| **Hooks (6 Python scripts)** | Claude Code Hooks API, Python3, stdin JSON format | Orchestrator routing decisions |
| **Skills (13 definitions)** | Claude Code Skills API, Bash, Codex CLI binary, Gemini CLI binary | Workflow execution |
| **Rules (7 files)** | Claude Code Rules loading mechanism | Agent behavior |
| **context-loader (Codex/Gemini)** | File system access to `.claude/`, Codex/Gemini skill APIs | Knowledge sharing |
| **Sub-agents** | Claude Code Task tool, Bash tool | Context isolation, parallel work |
| **Knowledge base (.claude/docs/)** | File system, consistent write conventions | All agents |
| **Codex CLI** | OpenAI API key, `codex` binary, `gpt-5.2-codex` model | Design review, debugging |
| **Gemini CLI** | Google API key, `gemini` binary, `gemini-3-pro-preview` model | Research, multimodal |

---

## 4. Implicit Assumptions

These are not stated by the author but are load-bearing for the architecture:

### A1: Model capability differences are stable
The entire delegation logic assumes Claude Code is mediocre at design reasoning while Codex excels. This maps to a specific model generation (Sonnet 4 vs GPT-5.2-codex), not to the CLI tool itself. **If Claude's underlying model improves at reasoning, or if OpenAI's model regresses, the delegation rules become wrong.**

### A2: CLI invocation overhead is acceptable
Each delegation spawns a new process, loads context via context-loader, runs inference, and returns. The latency and cost of this round-trip are assumed to be justified by quality improvement. **No measurement framework is provided to validate this assumption.**

### A3: Keyword-based routing is sufficient
The agent-router Hook uses string matching (`"設計" in prompt_lower`). This assumes user intent is reliably expressed through keywords. In practice:
- "How should I design this?" → correctly routes to Codex
- "Fix the design file rendering" → incorrectly routes to Codex (it's a bug fix, not a design decision)
- English/Japanese mixed input may miss triggers

### A4: The orchestrator has spare capacity
The architecture assumes Claude Code can manage orchestration metadata (hook outputs, delegation results, knowledge base updates) without this overhead itself consuming significant context. With 7 rules, 13 skills, and 6 hooks all loading into the system prompt, the "lightweight orchestrator" may already be heavy.

### A5: Three agents is the right number
The template is structurally hardcoded for exactly three CLIs. Adding a fourth (e.g., a specialized security analysis agent) would require modifying hooks, rules, skills, and the knowledge-sharing mechanism. **The architecture is not agent-count-agnostic.**

### A6: Bash-based CLI invocation is the optimal interface
Both Codex and Gemini are called via `bash` commands inside sub-agents. This means:
- No structured input/output protocol
- Output parsing relies on text conventions
- Error handling is ad-hoc (stderr suppressed with `2>/dev/null`)
- No retry logic, timeout management, or circuit-breaking

### A7: Sequential expertise model
The architecture assumes tasks decompose into "research → design → implement → review" phases, where each phase maps to a single best agent. In reality, many tasks require interleaved reasoning and implementation, or iterative research-implement cycles that don't fit a clean phase model.

---

## 5. Information Flow Analysis

### 5.1 Knowledge Write Path

```
Gemini research → .claude/docs/research/{topic}.md → (file system)
Codex review    → returned to sub-agent → summarized → main context
Design decisions → .claude/docs/DESIGN.md → (file system)
CLI logs        → .claude/logs/cli-tools.jsonl → (file system)
```

**Observation**: Gemini's outputs are persisted to disk; Codex's outputs are ephemeral (exist only in the sub-agent's return value). This is an asymmetry — if Codex's design review contains valuable reasoning, it is lost after the session unless manually recorded.

### 5.2 Knowledge Read Path

```
Claude Code  → reads CLAUDE.md, rules/, docs/ at session start
Codex CLI    → context-loader reads .claude/ at task start
Gemini CLI   → context-loader reads .claude/ at task start
```

**Observation**: The read path is snapshot-based. If Claude Code updates DESIGN.md mid-session, a subsequently spawned Codex sub-agent will read the updated version, but an already-running Gemini process will not. There is no event-driven knowledge synchronization.

### 5.3 Control Flow (Hook-Driven)

```
User input
  → UserPromptSubmit Hook (agent-router.py)
    → stdout: suggestion message (e.g., "Consider consulting Codex")
      → Claude Code decides whether to act on suggestion
        → If yes: spawn sub-agent → bash → CLI
        → If no: proceed normally
```

**Key detail**: Hooks produce suggestions, not commands. Claude Code retains discretion. This means the routing is non-deterministic — the same input may or may not trigger delegation depending on the orchestrator's current context state.

---

## 6. Structural Summary

| Aspect | Assessment |
|--------|-----------|
| **Coherence** | High — the components fit together logically and the information flow is clear |
| **Coupling** | High — tightly coupled to three specific CLI tools, their command syntax, and their current model capabilities |
| **Extensibility** | Low — adding/removing/replacing an agent requires changes across hooks, rules, skills, and context-loaders |
| **Measurability** | Absent — no metrics, benchmarks, or feedback loops to validate that delegation improves outcomes |
| **Robustness** | Medium — sub-agent pattern provides isolation, but no error recovery, retry, or fallback mechanisms |
| **Temporal stability** | Low — architecture is optimized for a specific moment in model capability landscape |
