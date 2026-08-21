# Troubleshooting Guide

This guide covers common issues, error patterns, and solutions when using Loop Engineer Skill (LES).

---

## Quick Diagnosis

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| LES doesn't engage | Phase 0 declined (PASSED_THROUGH) | Check if task is qualifiable; use explicit `/loop-engineer` |
| Loop runs forever | Budget not enforced | Verify brake checks run every pass; check iteration counter |
| Same failure repeats | Repeat-failure detector not firing | Check error signature normalisation; verify Phase 7 records prior attempts |
| Verifier says MET but no evidence | Verification checklist skipped | MET without evidence = FAILED; check Phase 6 evidence standards |
| Loop terminates silently | No summary written | Phase 8 mandatory for every terminal state |
| Scope creep | Scope check not enforced | Phase 5 ledger must include "Scope check: PASS/FAIL" |
| Maker=Verifier | Binding collision not resolved | Deterministic command > verification skill > fresh subagent > inline |

---

## Phase-by-Phase Issues

### Phase 0: Qualify

**Issue:** LES engages on trivial tasks (typo fixes, questions)
```
Root cause: Phase 0 qualification logic not strict enough
Fix: Ensure Phase 0 checks for:
  - Single-shot question/lookup/explanation
  - Trivial edit with no testable outcome
  - No verifiable success condition
  - Explicit quick-answer request
```

**Issue:** LES doesn't engage on qualifying tasks
```
Root cause: Phase 0 too aggressive or implicit trigger not matching
Fix: 
  - Use explicit invocation: /loop-engineer <prompt>
  - Install UserPromptSubmit hook for deterministic engagement
  - Check skill description matches your prompt phrasing
```

### Phase 1: Comprehend

**Issue:** Objective not checkable ("make it better", "improve performance")
```
Root cause: Vague objective not converted to outcome
Fix: Reframe as checkable outcome:
  - "make it better" → "Lighthouse performance ≥ 90 on mobile"
  - "improve performance" → "p95 on /api/search < 200ms over 100 requests"
```

**Issue:** Implied success conditions missing
```
Root cause: Only explicit conditions captured
Fix: Always add implied conditions:
  - "fix login bug" → "and don't break other tests"
  - "refactor X" → "and all existing tests pass"
  - "add feature Y" → "and no regressions in Z"
```

**Issue:** Scope not explicit
```
Root cause: In-scope/out-of-scope lists vague or missing
Fix: Concrete lists:
  - In scope: `src/components/checkout/`, `e2e/checkout/`
  - Out of scope: `src/api/`, `database migrations`, "don't touch auth module"
```

### Phase 2: Bind

**Issue:** Wrong skill bound to role
```
Root cause: Scoring heuristic weights not optimal for your skill set
Debug: Check ledger for binding rationale:
  - DomainMatch (×4): Does skill description name your domain?
  - RoleFitness (×3): Can skill actually perform this role?
  - Specificity (×2): Narrow beats broad
  - TrustPrecedence (×1): User-authored > Anthropic > Org > Individual
  - RedundancyPenalty (-3): Already bound to another role?
```

**Issue:** No skill available for required role
```
Root cause: Required skill not installed
Fix: Graceful degradation ladder:
  1. find-skills → search for installable skill
  2. Native tools (git diff, pytest, curl)
  3. LES inline (reduced confidence recorded)
Record which rung used in ledger and summary residual risks.
```

**Issue:** Maker and Verifier same skill
```
Root cause: Collision resolution not applied
Fix: Priority order:
  1. Deterministic command (npm test, pytest, tsc --noEmit)
  2. Dedicated verification skill (verification-before-completion, test-master)
  3. Fresh-context subagent (goal + artefact only)
  4. LES inline (reduced confidence)
```

### Phase 3: Goal File

**Issue:** Criteria not machine-checkable
```
Root cause: Vague criteria written to goal file
Fix: Convert using goal-contract.md patterns:
  - "Tests should pass" → "npm test -- --run exits 0, 0 failures"
  - "Make it fast" → "p95 on POST /api/search < 200ms over 100 requests"
  - "Clean code" → "eslint . --max-warnings 0 exits 0"
```

**Issue:** Goal file edited mid-loop
```
Root cause: Agent modified goal to match progress
Fix: Goal file is IMMUTABLE after Phase 3. Only waivers appended.
If goal wrong → GOAL_INVALIDATED → new loop with corrected goal.
```

### Phase 4: Act

**Issue:** Maker re-sends original prompt on retry
```
Root cause: Not using remediation brief
Fix: On iterations 2+, Maker receives remediation brief:
  Criterion: <ID and text>
  Expected: <from goal>
  Observed: <evidence>
  Diagnosis: <why failed — not what to type>
  Bound skill: <Remediator>
  Attempt N of M: <budget>
  Prior attempts: <what tried and why it didn't work>
```

**Issue:** Maker changes out-of-scope files
```
Root cause: Scope discipline not enforced
Fix: Phase 5 ledger must include "Scope check: PASS/FAIL"
If FAIL → remediation must include revert or waiver
```

### Phase 5: Observe

**Issue:** Fixes applied during observation
```
Root cause: Observation phase used for repair
Fix: Observation = evidence gathering ONLY. Do not fix.
"Note the finding, carry it to Phase 7."
```

**Issue:** Ledger missing information
```
Root cause: Incomplete observation
Required per iteration:
  - Actors who ran, changes made
  - Criterion status table (Prev/Now/Evidence)
  - Scope check: PASS/FAIL
  - Ratchet advanced: yes/no
  - Errors/warnings/surprises
```

### Phase 6: Verify

**Issue:** Verifier inherits Maker's reasoning
```
Root cause: Same context/session as Maker
Fix: Fresh context required:
  - Deterministic command (strongest)
  - Fresh subagent with goal + artefact only
  - Different verification skill
  Record reduced confidence if same session used.
```

**Issue:** MET without evidence
```
Root cause: Evidence standards not enforced
Fix: Phase 6 checklist — every status needs evidence.
MET without evidence = FAILED (recorded as such).
```

**Issue:** Ratchet not re-checked
```
Root cause: Locked criteria assumed still MET
Fix: Phase 6 must re-verify ALL locked criteria every iteration.
Regression = locked MET criterion fails later.
```

### Phase 7: Remediate

**Issue:** Same approach retried repeatedly
```
Root cause: Repeat-failure detector not firing
Fix: Normalise error signatures (strip line numbers, timestamps).
2nd identical failure → change approach/bind different Remediator.
3rd → NO_PROGRESS.
```

**Issue:** Budget silently exceeded
```
Root cause: Budget check only at end
Fix: Brakes run EVERY pass in Phase 7, in order:
  1. Human gate
  2. Repeat-failure
  3. Stall detector
  4. Regression cap
  5. Iteration budget
  6. Environment failure
```

**Issue:** Human gate not triggering for irreversible actions
```
Root cause: GUARDED class not selected
Fix: GUARDED mandatory for:
  - Schema migrations, data deletion, force-push
  - Credentials, IAM changes, payment paths, production
GUARDED adds human gates at pre-Act AND pre-Terminate.
```

### Phase 8: Terminate

**Issue:** No summary written for failure states
```
Root cause: Silent exit on failure
Fix: EVERY terminal state produces written summary.
Phase 8 mandatory — no silent exits.
```

**Issue:** Failure state reported as success
```
Root cause: Optimism bias in reporting
Fix: Reporting discipline:
  1. Lead with terminal state
  2. Never soften failure to success (BUDGET_EXHAUSTED ≠ GOAL_MET)
  3. Residual risks mandatory on EVERY state including GOAL_MET
```

---

## Common Error Patterns

### "The loop is spinning but not converging"

**Diagnosis:**
- Check ratchet: are criteria being locked?
- Check stall detector: `no_progress_limit` reached?
- Check repeat-failure: same error signature twice?
- Check remediation briefs: are they diagnosing root cause or symptoms?

**Fix:** If approach is wrong, terminate `NO_PROGRESS` and start new loop with different approach.

### "All criteria MET but I don't trust the result"

**Diagnosis:**
- Check verification confidence level in summary (HIGH/MEDIUM/REDUCED/LOW)
- Check residual risks section
- Were any criteria HUMAN_JUDGEMENT without user confirmation?
- Were fallbacks used (recorded in actors table)?

**Fix:** Residual risks section must honestly report what's unproven.

### "The loop made changes I didn't ask for"

**Diagnosis:**
- Check scope lists in goal file
- Check Phase 5 ledger scope check
- Were out-of-scope changes waived?

**Fix:** Explicit in-scope/out-of-scope lists. Scope violations = revert or waive.

### "I need to resume a BUDGET_EXHAUSTED loop"

**Process:**
1. Goal file is unchanged and valid (immutable)
2. Locked criteria (ratchet) carry forward
3. Outstanding criteria have last diagnosis
3. Prior attempts listed so they won't be repeated
4. User extends budget → append to goal file as waiver-class entry
5. Continue ledger and iteration numbering

---

## Debugging Checklist for Failed Loops

When a loop terminates in a failure state, verify:

- [ ] **Phase 0:** Task actually qualifiable? (Not question/trivial edit)
- [ ] **Phase 1:** Objective checkable outcome? Implied conditions captured?
- [ ] **Phase 2:** Right skills bound? Maker≠Verifier? Fallbacks documented?
- [ ] **Phase 3:** Criteria machine-checkable? Scope explicit? Budgets recorded?
- [ ] **Phase 4:** Maker received remediation brief (not original prompt) on retry?
- [ ] **Phase 5:** Ledger factual? Scope check PASS? No fixes during observation?
- [ ] **Phase 6:** Fresh context? Evidence for every status? Ratchet re-checked?
- [ ] **Phase 7:** Brakes run in order? Human gate before budget? Repeat-failure detected?
- [ ] **Phase 8:** Terminal state named? Summary written? Residual risks included?

---

## Getting Help

If troubleshooting doesn't resolve the issue:

1. **Check the ledger** — it contains the complete iteration trace
2. **Review the summary** — it has the terminal state rationale
3. **File a GitHub Issue** with:
   - Loop class and terminal state
   - Relevant ledger/summary excerpts
   - What you expected vs what happened
4. **GitHub Discussions** for usage questions

---

## Known Limitations

| Limitation | Workaround |
|------------|------------|
| No deterministic command for UI visual criteria | Use `webapp-testing`/`agent-browser` + screenshot comparison |
| HUMAN_JUDGEMENT criteria require user presence | Design criteria to be proxy-checkable where possible |
| Ratchet can't detect semantic regressions (only status) | Add explicit regression criteria if needed |
| Single-threaded loop (no parallel iteration) | Use subagent-driven-development as REMEDIATOR for parallel work |
| Context window growth with long ledgers | Ledger is append-only; consider `BUDGET_EXHAUSTED` resume for very long loops |