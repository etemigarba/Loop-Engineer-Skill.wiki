# Frequently Asked Questions

## General Questions

### Q: What is Loop Engineer Skill (LES)?
A: LES is a **meta-skill** for Claude Code that wraps any agent task in a bounded, self-correcting **Act → Observe → Verify → Retry → Stop** loop. It binds your installed skills as actors (Maker, Observer, Verifier, Remediator) around a machine-checkable goal file.

### Q: How is LES different from other orchestration skills?
A: LES sits **above** workflow skills like `/systematic-implementation`, `/debug-and-fix-bugs`, `/production-ready-workflow`. It contributes the **control loop** (goals, verification, budgets, termination); they contribute the **domain expertise**. LES never reimplements what an installed skill already does.

### Q: Can LES really engage automatically on every prompt?
A: **Only with the UserPromptSubmit hook.** A skill alone cannot intercept the Send button — skills are model-invoked (probabilistic). The hook is the only mechanism that fires deterministically on every prompt. See [Auto-Engagement Setup](Auto-Engagement-Setup.md).

### Q: What happens if I don't install the hook?
A: LES still works via **implicit trigger** (skill description matches outcome-shaped requests like "keep going until...") or **explicit invocation** (`/loop-engineer`). You just don't get deterministic on-every-prompt engagement.

---

## Installation & Setup

### Q: Where should I install LES — globally or project-scoped?
A: **Global** (`~/.claude/skills/loop-engineer/`) makes it available in every project. **Project-scoped** (`.claude/skills/loop-engineer/`) keeps it local to one repository. Choose based on your workflow.

### Q: Do I need to install all the dependencies listed in DEPENDENCIES.md?
A: **No.** LES gracefully degrades. Missing skills fall back to native tools or inline handling with reduced confidence noted in the ledger. No single dependency is required for LES to function.

### Q: What are the minimum dependencies for basic operation?
A: At minimum, have a deterministic verifier available:
- Native commands: `npm test`, `pytest`, `cargo test`, `go test`, `tsc --noEmit`, `eslint`
- OR install: `claude skill install obra/superpowers` (for `verification-before-completion`)

For observation, native tools work: `git diff --stat`, build output, test output.

### Q: The installer says "SKILL.md must sit directly inside loop-engineer/". What does this mean?
A: If the archive extracted into a nested `loop-engineer/loop-engineer/` folder, flatten it. The structure should be:
```
.claude/skills/loop-engineer/SKILL.md
.claude/skills/loop-engineer/references/
.claude/skills/loop-engineer/assets/
```

---

## Loop Mechanics

### Q: What are the loop classes and when should I use each?

| Class | Use When | Max Iterations | Human Gate |
|-------|----------|----------------|------------|
| `TIGHT` | Single file/function, fast checks | 3 | None |
| `STANDARD` | Feature, refactor, bug hunt | 5 | None |
| `DEEP` | Multi-component, migration, greenfield | 8 | Goal approval |
| `GUARDED` | Destructive, security, production, irreversible | 5 | Pre-Act + Pre-Terminate |

**GUARDED is mandatory** for: schema migrations, data deletion, force-push, credentials, IAM changes, payment paths, production touch.

### Q: What makes a criterion "machine-checkable"?
A: A criterion is machine-checkable when a named check returns pass/fail **without anyone forming an opinion**. Three properties:
1. **Observable** — names a command, file state, response, or measurement
2. **Binary** — pass or fail, no scale
3. **Attributable** — a specific actor can run it and paste the evidence

### Q: Why can't the Maker also be the Verifier?
A: **An actor that observes its own work tends to observe success.** This is the single most important rule in LES. The Verifier must be independent:
1. Deterministic command (strongest)
2. Dedicated verification skill
3. Fresh-context subagent
4. LES inline check (last resort, reduced confidence)

### Q: What is the "ratchet" and why does it matter?
A: Once a criterion is verified `MET` with evidence, it is **locked**. Later iterations must protect it while working on the rest. If a locked criterion fails later, that's a **regression** — not a new failure. Regressions go to the top of the remediation queue. Two regressions on the same criterion means the approach is wrong → `NO_PROGRESS`.

The ratchet converts an oscillating loop into a converging one.

### Q: What happens if the loop can't achieve the goal?
A: It terminates in a **named failure state** with a written summary:
- `BUDGET_EXHAUSTED` — iterations spent, reports distance to goal
- `NO_PROGRESS` — stalled or regressing, recommends new approach
- `BLOCKED_ON_HUMAN` — needs credential/decision, states exact unblock
- `UNRECOVERABLE` — environment failure, states specific blocker

All are **resumable** — the goal file is immutable, locked criteria carry forward.

### Q: What if the goal turns out to be wrong mid-loop?
A: **Do not edit the goal file.** Terminate `GOAL_INVALIDATED`, write a summary explaining what was learned, and start a new loop with a corrected goal. A fresh goal file with a fresh timestamp keeps the record honest.

---

## Verification & Evidence

### Q: What counts as "evidence" for a criterion?
A: Depends on criterion type:

| Type | Acceptable Evidence |
|------|---------------------|
| Test/build/lint | Command, exit code, summary output |
| Performance | Measurement, sample size, conditions |
| Behavioural/UI | Screenshot, DOM assertion, interaction trace |
| API/integration | Request, response status, body fields |
| Absence ("no mock data") | Search command + empty result |
| Security | Scanner name, version, findings by severity |
| HUMAN_JUDGEMENT | User's explicit confirmation, quoted |

**Rule:** A criterion marked `MET` without evidence is recorded as `FAILED`.

### Q: What are HUMAN_JUDGEMENT criteria?
A: Some real goals resist quantification ("the landing page should feel premium"). Handle in two ways:
1. **Proxy it** — convert to checkable sub-criteria (token system, contrast ratios, etc.)
2. **Gate it** — mark `HUMAN_JUDGEMENT` in Check column. Verifier may NEVER mark `MET`. Only user can confirm at Phase 8.

A goal file made entirely of `HUMAN_JUDGEMENT` criteria signals Phase 0 should have returned `PASSED_THROUGH`.

---

## Troubleshooting

### Q: LES isn't engaging when I think it should. Why?
A: Check Phase 0 qualification. LES declines for:
- Single-shot questions
- Trivial edits with no verifiable outcome
- Tasks with no checkable success condition
- Explicit quick-answer requests

If your task qualifies but LES doesn't engage, try explicit invocation: `/loop-engineer your prompt here`

### Q: The loop keeps repeating the same failure. Why isn't it stopping?
A: The **repeat-failure detector** should catch this: same error signature twice consecutively → change approach or terminate. If it's not firing, check:
- Error signature normalisation (are line numbers/timestamps being stripped?)
- Phase 7 is recording "Prior attempts" in remediation brief
- The loop class budget allows enough iterations for detector to fire

### Q: I'm getting `NO_PROGRESS` but work is being done. Why?
A: **Stall detector** triggers on `no_progress_limit` consecutive iterations with **no status change in ANY criterion**. Not "no work done" — work usually happens. No *status change*. If the loop is making progress but not changing criterion statuses, the approach isn't closing gaps.

### Q: The Verifier says a criterion is MET but I don't see evidence in the ledger.
A: **MET without evidence = FAILED** in LES. This is deliberately harsh. Check Phase 6 verification checklist — every status must carry evidence. If evidence is missing, the criterion is recorded as FAILED and remediation is triggered.

### Q: Can I extend the iteration budget mid-loop?
A: Yes. When the user extends:
1. Append to goal file as waiver-class entry with who authorised and new limit
2. Continue existing ledger and iteration numbering
3. Keep the ratchet — locked criteria stay locked
4. Reset stall counter **only if approach changed**

---

## Licensing & Legal

### Q: Is LES really MIT licensed with no strings attached?
A: **Yes.** LES bundles **no third-party content**. Every skill in the routing table is referenced by name only — no copyrighted content is copied or redistributed. Referencing a skill by name is not a licensing event (like a command name). The MIT release is clean with no inherited obligations.

### Q: What about the skills in the routing table with copyleft licences (CC-BY-SA, GPL)?
A: They are **referenced only**, not bundled. LES invokes installed skills rather than redistributing them. The restriction is on bundling only — which LES does not do. See `skill/THIRD-PARTY-ATTRIBUTIONS.md` for the full audit.

### Q: Can I use LES in a commercial product?
A: **Yes.** MIT licence permits commercial use, modification, distribution, sublicensing, and selling. No permission required.

### Q: Can I modify LES and redistribute it?
A: **Yes.** MIT licence permits modification and redistribution. If you bundle third-party skill content (not just reference), you must comply with their licences. See `skill/references/licence-policy.md` for the rules.

---

## Advanced Usage

### Q: How do I add a custom skill to LES's routing?
A: Add a row to the appropriate table in `skill/references/skill-binding.md` Section 3. No licence action needed — referencing by name is not redistribution. If the skill has no licence file, note it in `THIRD-PARTY-ATTRIBUTIONS.md` as "Ref / No-Bundle".

### Q: Can I create a custom loop class?
A: Yes. See [Extending LES](Extending-LES.md) — Adding a New Loop Class. Define budgets, human gates, and update Phase 0 qualification logic.

### Q: How do I run multiple loops in sequence?
A: Each loop produces a goal file, ledger, and summary. For sequential workflows, use the summary's "Next action" to trigger the next loop. The `handoff` skill can capture state at session boundaries.

### Q: Can LES work with subagents/parallel agents?
A: Yes. Bind `subagent-driven-development` or `dispatching-parallel-agents` as REMEDIATOR when "task is too large for one Maker". The subagents operate within the loop's goal/verification framework.

---

## Still Have Questions?

- **GitHub Issues:** [Bug reports, feature requests](https://github.com/etemigarba/Loop-Engineer-Skill/issues)
- **GitHub Discussions:** [General questions, usage help](https://github.com/etemigarba/Loop-Engineer-Skill/discussions)
- **Documentation:** [docs/](docs/) directory for deep technical guides