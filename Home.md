# Loop Engineer Skill (LES) Wiki

Welcome to the Loop Engineer Skill wiki — the comprehensive guide to building self-correcting agent loops with Claude Code.

---

## 🎯 Quick Start

| Task | Command |
|------|---------|
| Install globally | `./install.sh` |
| Install project-scoped | `./install.sh project` |
| Auto-engagement hook | `./install.sh --with-hook` |
| Run a loop | `/loop-engineer make all tests pass` |
| Check skill status | `/skills` |

---

## 📚 Core Concepts

### What is Loop Engineering?

Loop engineering is the practice of designing **automated, repeating cycles** for AI agents — shifting the human role from writing one-off prompts to building **self-correcting systems** that act, observe results, and iterate until a goal is met.

### The Core Cycle

```
ACT → OBSERVE → VERIFY → RETRY → STOP
```

- **Act:** AI makes decision, generates code, invokes tools
- **Observe:** System checks output, runs validation tests
- **Verify/Retry:** If objective not met, feedback refines approach
- **Stop:** Loop terminates on success criteria or budget limit

### Why LES?

Most skills know **how to do work**. Almost none know **when to stop**, **how to prove they're done**, or **what to do when they're not**. LES supplies that missing control layer:

| Gap | LES Provides |
|-----|--------------|
| "Done" is a feeling | Written goal with machine-checkable criteria |
| Maker judges own work | Maker–checker separation |
| Loops run forever | Budgets, brakes & named exits |
| One skill does everything | Skill-of-skills orchestration |

---

## 🏗 Architecture Overview

LES is a **meta-skill** that orchestrates your installed skills as actors:

| Role | Responsibility | Example Skills |
|------|----------------|----------------|
| **MAKER** | Does the work | `/systematic-implementation`, `/debug-and-fix-bugs` |
| **OBSERVER** | Reports what happened | `task-observer`, native tools (`git diff`) |
| **VERIFIER** | Tests if goal met | `verification-before-completion`, deterministic commands |
| **REMEDIATOR** | Fixes gaps | `/debug-and-fix-bugs`, `/production-ready-workflow` |
| **PLANNER** | Decomposes (DEEP only) | `writing-plans`, `architecture-designer` |

**Golden rule:** VERIFIER ≠ MAKER. Deterministic commands (test runners, linters) are the strongest verifiers.

---

## 🔄 The 8-Phase Loop

| Phase | Name | Purpose |
|-------|------|---------|
| 0 | **Qualify** | Gate: decline trivial/non-verifiable tasks |
| 1 | **Comprehend** | Extract objective, domains, constraints, success conditions |
| 2 | **Bind** | Score & bind skills to roles (MAKER, OBSERVER, VERIFIER, REMEDIATOR) |
| 3 | **Goal File** | Write immutable `<slug>-<ts>-goal.md` with criteria |
| 4 | **Act** | MAKER executes with remediation brief |
| 5 | **Observe** | Append factual ledger (changes, criterion statuses) |
| 6 | **Verify** | VERIFIER tests criteria with evidence (fresh context) |
| 7 | **Remediate** | Per-gap brief → bind REMEDIATOR → back to Act |
| 8 | **Terminate** | Named terminal state + written summary |

**Brakes run every pass:** Human gate → Repeat-failure → Stall → Regression → Budget → Environment

---

## 📋 Terminal States

Every loop ends in **exactly one** named state with a **written summary**:

| State | Meaning | Success? |
|-------|---------|----------|
| `GOAL_MET` | All criteria verified with evidence | ✅ |
| `GOAL_MET_WITH_WAIVER` | All met except formally waived | ⚠️ Qualified |
| `BUDGET_EXHAUSTED` | Iteration budget spent | ❌ Resumable |
| `NO_PROGRESS` | Stall or regression cap | ❌ Resumable |
| `BLOCKED_ON_HUMAN` | Needs decision/credential | ⏸️ Resumable |
| `UNRECOVERABLE` | Environment failure | ❌ After fix |
| `GOAL_INVALIDATED` | Goal was wrong | 🔄 New loop |
| `PASSED_THROUGH` | Phase 0 declined | N/A |

---

## 📁 Artefacts

Written to `.claude/loops/` in project root:

| File | Lifecycle | Purpose |
|------|-----------|---------|
| `<slug>-<ts>-goal.md` | **Immutable** after Phase 3 | The contract |
| `<slug>-<ts>-ledger.md` | **Append-only** | What happened per iteration |
| `<slug>-<ts>-summary.md` | Written **once** at termination | The verdict |

---

## 🔧 Installation

### Prerequisites
- [Claude Code](https://claude.ai/code)
- Git
- Node.js (bundled with Claude Code)

### Quick Install

```bash
git clone https://github.com/etemigarba/Loop-Engineer-Skill.git
cd Loop-Engineer-Skill
./install.sh          # Linux/macOS/WSL/Git Bash
# OR
.\install.ps1         # Windows PowerShell
```

### Auto-Engagement Hook

For LES to engage on **every prompt automatically**:

```bash
./install.sh --with-hook
```

This installs a `UserPromptSubmit` hook that injects the engagement directive on every prompt. See `skill/assets/user-prompt-submit-hook.md` for details.

> **Note:** A skill alone cannot intercept the Send button. The hook is the only mechanism that fires deterministically.

---

## 🎓 Usage Examples

### Explicit Invocation
```
/loop-engineer make all the E2E specs pass, don't just skip the broken ones
```

### Implicit Trigger
> "keep going until the build is green"  
> "get test coverage to 80%"  
> "verify it actually works before telling me you're done"

### Loop Classes

| Class | Use When | Max Iterations | Human Gate |
|-------|----------|----------------|------------|
| `TIGHT` | Single file/function, fast checks | 3 | None |
| `STANDARD` | Feature, refactor, bug hunt | 5 | None |
| `DEEP` | Multi-component, migration, greenfield | 8 | Goal approval |
| `GUARDED` | Destructive, security, production, irreversible | 5 | Pre-Act + Pre-Terminate |

---

## 📖 Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | Deep architecture walkthrough |
| [Loop Lifecycle](docs/LOOP_LIFECYCLE.md) | Phase-by-phase execution guide |
| [Skill Selection](docs/SKILL_SELECTION.md) | How LES picks and binds skills |
| [Goal File Schema](docs/GOAL_FILE_SCHEMA.md) | Complete format specification |
| [Verification Protocols](docs/VERIFICATION_PROTOCOLS.md) | Evidence standards, ratchet, maker-checker |
| [Error Handling](docs/ERROR_HANDLING.md) | Failure modes, fallbacks, recovery |
| [Budgets & Stop Conditions](docs/BUDGETS_AND_STOP_CONDITIONS.md) | Brake checks, terminal states |
| [Extending LES](docs/EXTENDING_LES.md) | Adding roles, criteria, loop classes |

---

## 🧪 Examples

| Example | Description | Terminal State |
|---------|-------------|----------------|
| [E2E Green Loop](examples/e2e-green-loop/) | "Make all E2E specs pass" | `GOAL_MET` |
| [Performance Budget](examples/performance-budget/) | "p95 < 200ms on /api/search" | `BUDGET_EXHAUSTED` |
| [Security Hardening](examples/security-hardening/) | "Zero critical security findings" | `GOAL_MET` |
| [UI Regression](examples/ui-regression/) | "No visual regressions on checkout" | `GOAL_MET_WITH_WAIVER` |

Each example includes: prompt, goal file, ledger trace, summary, and conversational summary.

---

## 🔌 Dependencies

LES **references** (does not bundle) third-party skills. Install for full capability:

```bash
# Core verification
claude skill install obra/superpowers
claude skill install jeffallan/claude-skills
claude skill install skillcreatorai/ai-agent-skills

# Observation
claude skill install rebelytics/one-skill-to-rule-them-all

# User-authored (required for full function)
# /systematic-implementation, /debug-and-fix-bugs, /production-ready-workflow, /frontend-ui-ux-designer
```

See [DEPENDENCIES.md](DEPENDENCIES.md) for complete list with installation commands.

---

## ⚖️ Licence

**MIT License** — Copyright (c) 2026 **Professor Etemi Joshua Garba**

> LES bundles **no third-party content**. Every skill in the routing table is referenced by name only. The MIT release is clean with no inherited obligations. See `skill/THIRD-PARTY-ATTRIBUTIONS.md` for the full audit.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes (respecting `skill/references/licence-policy.md`)
4. Run validation (when available)
5. Submit a PR

**Governance rule:** LES is reference-only. Do not vendor third-party skill content.

---

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/etemigarba/Loop-Engineer-Skill/issues)
- **Discussions:** [GitHub Discussions](https://github.com/etemigarba/Loop-Engineer-Skill/discussions)
- **Documentation:** [docs/](docs/) directory

---

> **Loop Engineer** — Because "it works on my machine" is not a terminal state.