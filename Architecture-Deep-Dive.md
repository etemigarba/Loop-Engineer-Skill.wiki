# Architecture Deep Dive

This page provides a comprehensive architectural overview of the Loop Engineer Skill (LES).

---

## High-Level Architecture

LES is a **meta-skill** — a skill that orchestrates other skills. It does not perform domain work itself; it provides the *control loop* that makes domain work verifiable and bounded.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         USER PROMPT                                     │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PHASE 0: QUALIFY                                   │
│  Fast decline for trivial/non-verifiable tasks → PASSED_THROUGH        │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PHASE 1: COMPREHEND                                │
│  Objective extraction, domain detection, implied conditions, reversibility│
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PHASE 2: BIND                                      │
│  Score installed skills → bind MAKER, OBSERVER, VERIFIER, REMEDIATOR   │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PHASE 3: GOAL FILE                                 │
│  Write immutable `<slug>-<ts>-goal.md` with machine-checkable criteria │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    LOOP BODY: PHASES 4–7                                │
│  ┌────────┐  ┌──────────┐  ┌────────┐  ┌───────────┐                   │
│  │ ACT    │──│ OBSERVE  │──│ VERIFY │──│ REMEDIATE │                   │
│  │ Maker  │  │ Observer │  │Verifier│  │ per gap   │                   │
│  └────────┘  └──────────┘  └────┬───┘  └─────┬─────┘                   │
│       ▲                         │           │                            │
│       │                         │           ▼                            │
│       │              ┌──────────┴───────────┐                            │
│       └─────────────│ BRAKE CHECKS (every pass)                        │
│                     │ 1. Human gate                                     │
│                     │ 2. Repeat-failure detector                       │
│                     │ 3. Stall detector                                │
│                     │ 4. Regression cap                                │
│                     │ 5. Iteration budget                              │
│                     │ 6. Environment failure                           │
│                     └─────────────────────────────────────────────────┘
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      PHASE 8: TERMINATE & REPORT                        │
│  Exactly one terminal state + written summary (mandatory)              │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Design Principles

### 1. Skill-of-Skills (Reference-Only Architecture)

LES **never bundles** third-party skill content. It references skills by name at runtime.

| Consequence | Explanation |
|-------------|-------------|
| **Clean MIT licence** | No inherited obligations; no copyleft contamination |
| **Always current** | Referenced skills improve when their authors improve them |
| **Zero maintenance** | New skills matching routing patterns auto-discovered |

The routing table in `skill/references/skill-binding.md` maps domains/gaps to skill *names*. At runtime, LES checks which of those skills are actually installed and scores them.

### 2. Maker–Checker Separation (Load-Bearing Rule)

The single most important architectural rule: **the actor that produces work cannot be its sole judge.**

```
Priority order for Verifier selection:
1. Deterministic command (npm test, pytest, tsc --noEmit, curl probe)
2. Dedicated verification skill (verification-before-completion, test-master)
3. Fresh-context subagent (goal file + artefact only, no Maker reasoning)
4. LES inline check (last resort, reduced confidence recorded)
```

A deterministic command is the strongest verifier because it has no narrative to defend and cannot rationalise its output.

### 3. Immutability of the Goal Contract

The goal file is **immutable after Phase 3**. This prevents the "moving goalpost" failure mode.

- **Waivers** are the only modification — appended, never editing criteria in place
- **GOAL_INVALIDATED** is the correct response when the goal was wrong
- Creates an honest audit trail of what was actually agreed to

### 4. The Ratchet (Convergence Mechanism)

Without the ratchet, loops oscillate: fix C1 → break C2 → fix C2 → break C1 → ...

```
Once a criterion is verified MET with evidence → LOCKED
Later iteration shows it failing → REGRESSION (not new failure)
Regression handling:
  • Goes to TOP of remediation queue
  • Two regressions on same criterion → approach is wrong → NO_PROGRESS
  • Every regression appears in final summary (even if later fixed)
```

The ratchet converts an oscillating system into a converging one.

---

## Component Specifications

### Phase 0: Qualify (The Gate)

**Decline conditions (any one triggers `PASSED_THROUGH`):**
- Single-shot question, lookup, explanation
- Trivial edit with no testable outcome
- No success condition checkable by anything but opinion
- User explicitly asked for quick answer

**Loop class selection:**
```
if (destructive || security-sensitive || production || irreversible) → GUARDED
else if (multi-component || migration || greenfield) → DEEP
else if (single file/function || fast checks) → TIGHT
else → STANDARD
```

### Phase 1: Comprehend

**Required outputs (written before any catalogue scan):**
- Objective: one sentence, outcome not activity
- Domains: frontend, backend, data, infra, security, docs, design
- Constraints: stack, files in/out of scope, style rules, deadlines
- Success conditions: explicit + implied
- Reversibility: yes/no (drives GUARDED)

### Phase 2: Bind

**Scoring formula:**
```
Score = DomainMatch×4 + RoleFitness×3 + Specificity×2 + TrustPrecedence×1 + RedundancyPenalty×-3
```

**Trust precedence (tie-breaker only):**
1. User-authored skills (systematic-implementation, debug-and-fix-bugs, production-ready-workflow, frontend-ui-ux-designer)
2. Anthropic skills (anthropics/skills)
3. Established-org skills (Trail of Bits, Sentry, Vercel, Microsoft, shadcn, Remotion, Currents)
4. Individual third-party skills

**Hard limits:**
- Max 1 skill per role per iteration
- Max 4 skills bound total across loop setup

### Phase 3: Goal File

**Location:** `.claude/loops/<slug>-<YYYYMMDDTHHMMSSZ>-goal.md`

**Required sections:**
- Metadata (Loop ID, Created, Class, Originating prompt)
- Objective (one sentence, outcome)
- Context (Domains, Stack, Reversible)
- Scope (In scope list, Out of scope list)
- Success criteria table (ID, Criterion, Check command, Expected, Status, Evidence)
- Bound actors table (Role, Skill/mechanism, Fallback, Notes)
- Budgets table (max_iterations, no_progress_limit, max_remediators_per_iteration, Human gate)
- Terminal states in play
- Waivers (append-only)

**Criterion quality gate:** Every criterion must be machine-checkable (observable, binary, attributable).

### Phases 4–7: Loop Body

- **Act:** Maker executes with goal criteria in context
- **Observe:** Observer appends factual ledger (what changed, criterion statuses)
- **Verify:** Verifier tests criteria against stated checks — fresh context, evidence required
- **Remediate:** For each gap, bind Remediator → back to Act
- **Brakes** (every pass): human gate → repeat-failure → stall → regression cap → iteration budget → environment failure

### Phase 8: Terminate & Report

**Terminal states (exactly one per loop):**

| State | Trigger | Success? | Resumable |
|-------|---------|----------|-----------|
| `GOAL_MET` | All criteria MET with evidence | Yes | — |
| `GOAL_MET_WITH_WAIVER` | All met except formally waived | Qualified | — |
| `BUDGET_EXHAUSTED` | max_iterations reached | No | Yes |
| `NO_PROGRESS` | Stall or regression cap | No | Yes |
| `BLOCKED_ON_HUMAN` | Needs decision/credential/approval | Paused | Yes |
| `UNRECOVERABLE` | Environment/dependency failure | No | After fix |
| `GOAL_INVALIDATED` | Goal was mis-specified | Aborted | New loop |
| `PASSED_THROUGH` | Phase 0 declined | N/A | — |

**Summary requirements (every state):**
1. Terminal state + objective (first line)
2. Criteria table (every criterion, status, evidence)
3. Iterations used vs budget
4. Actors invoked by role, including fallbacks
5. Waivers and deviations
6. Regressions
7. Residual risks (mandatory even on GOAL_MET)
8. Next action

---

## Data Flow & Artefacts

### Three Artefacts Per Loop

| Artefact | Lifecycle | Purpose |
|----------|-----------|---------|
| `<slug>-<ts>-goal.md` | Immutable after Phase 3 (waivers append only) | The contract |
| `<slug>-<ts>-ledger.md` | Append-only | What happened per iteration |
| `<slug>-<ts>-summary.md` | Written once at termination | The verdict |

**Location:** `.claude/loops/` in project root (created if absent)

### Slug Generation

```
slug = first meaningful words of prompt
       → lowercase
       → non-alphanumerics → single hyphens
       → stop words dropped
       → truncated to 48 chars
```

Example: `"make all the e2e specs pass, don't just skip the broken ones"`
→ `make-all-e2e-specs-pass-20260819T142530Z-goal.md`

---

## Failure Mode Analysis

| Failure Mode | How LES Prevents It |
|--------------|---------------------|
| Infinite loop | Iteration budget + stall detector + regression cap |
| Rationalising failure | Fresh-context Verifier, evidence requirement, ratchet |
| Moving goalposts | Immutable goal file, waiver protocol |
| Scope creep | Explicit in/out scope lists, scope check in ledger |
| Silent failure | Every terminal state produces written summary |
| Verification theatre | Evidence standards, deterministic command preference |
| Repeated same failure | Repeat-failure detector (2x same error → change approach) |
| Optimism bias | Residual risks mandatory on GOAL_MET |

---

## Security & Safety Considerations

### GUARDED Class Enforcement

Any task matching these patterns **must** route to GUARDED:
- Schema migrations
- Data deletion
- Force-push
- Credential/secret handling
- IAM/permission changes
- Payment paths
- Production touch

GUARDED adds human gates at **both** pre-Act and pre-Terminate.

### No Credential Handling in Loop

LES never handles credentials directly. Tasks needing credentials terminate `BLOCKED_ON_HUMAN` with the exact unblock required.

### Immutable Audit Trail

All three artefacts (goal, ledger, summary) provide a tamper-evident record of what was attempted, what succeeded, what failed, and why.

---

## Related Pages

- [Loop Lifecycle](Loop-Lifecycle.md) — Phase-by-phase execution guide
- [Skill Selection](Skill-Selection.md) — How skills are scored and bound
- [Goal File Schema](Goal-File-Schema.md) — Complete format specification
- [Verification Protocols](Verification-Protocols.md) — Evidence standards, ratchet, maker-checker
- [Budgets & Stop Conditions](Budgets-and-Stop-Conditions.md) — Brake checks, terminal states
- [Extending LES](Extending-LES.md) — Adding roles, criteria, loop classes