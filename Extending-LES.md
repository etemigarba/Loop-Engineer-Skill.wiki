# Extending LES

This guide covers the extension points in LES for contributors who need to adapt the loop engine to new domains, workflows, or requirements.

---

## Extension Philosophy

LES is designed for **controlled extension**. The core loop (Phases 0–8) is stable; extension happens at well-defined seams:

| Extension Point | Location | Stability |
|-----------------|----------|-----------|
| Loop classes | `SKILL.md` Phase 0, `goal-contract.md` budgets | Stable |
| Roles | `skill-binding.md` role registry | Stable |
| Criterion types | `goal-contract.md`, `observe-verify.md` evidence standards | Stable |
| Terminal states | `budgets-and-termination.md` | Stable |
| Scoring weights | `skill-binding.md` ranking heuristic | Tunable |
| Routing tables | `skill-binding.md` Section 3 | Extensible |
| Brake checks | `budgets-and-termination.md` Section 1 | Stable order |
| Artefact formats | `goal-template.md`, `summary-template.md` | Versioned |

**Golden rule:** Extensions must not weaken the core guarantees:
- Goal file immutability
- Maker≠Verifier separation
- Evidence requirement for MET
- Ratchet convergence
- Every terminal state produces summary

---

## Adding a New Loop Class

### When to Add a Class

Existing classes don't fit the task's risk profile, budget needs, or human gate requirements.

### Steps

1. **Define class parameters** in `references/goal-contract.md` budgets table:
   ```markdown
   | Budget | TIGHT | STANDARD | DEEP | GUARDED | NEW_CLASS |
   |---|---|---|---|---|---|
   | max_iterations | 3 | 5 | 8 | 5 | 12 |
   | no_progress_limit | 2 | 2 | 3 | 2 | 3 |
   | max_remediators_per_iteration | 1 | 2 | 2 | 1 | 3 |
   | Human gate | none | none | goal approval | pre-Act+pre-Terminate | custom |
   ```

2. **Add human gate rules** in `references/budgets-and-termination.md`:
   - When does the gate fire?
   - What approval is needed?

3. **Update Phase 0 qualification logic** in `SKILL.md`:
   ```markdown
   if (condition) → NEW_CLASS
   ```

4. **Add to goal template** (`assets/goal-template.md`):
   ```markdown
   - **Loop class:**   TIGHT | STANDARD | DEEP | GUARDED | NEW_CLASS
   ```

5. **Add to terminal states in play** list in goal template.

6. **Document use cases** in this file.

### Example: EXPLORATORY Class

```markdown
| Budget | EXPLORATORY |
|---|---|
| max_iterations | 15 |
| no_progress_limit | 5 |
| max_remediators_per_iteration | 3 |
| Human gate | goal approval + mid-loop checkpoints |
```
Use when: Research spike, unknown solution space, need for divergence before convergence.

---

## Adding a New Role

### When to Add a Role

A distinct responsibility not covered by existing roles (PLANNER, MAKER, OBSERVER, VERIFIER, REMEDIATOR).

### Steps

1. **Add to role registry** in `references/skill-binding.md`:
   ```markdown
   | Role | Question it answers | Non-negotiable constraint |
   |---|---|---|
   | NEW_ROLE | What question? | Constraint |
   ```

2. **Define binding rules:**
   - When is it required? (Always? Specific class? Specific criterion type?)
   - What skills can fill it?
   - What's the fallback ladder?

3. **Add to goal template** (`assets/goal-template.md`) Bound actors table.

4. **Add to Phase 2 binding logic** in `SKILL.md`:
   - When to bind (Phase 2? Phase 7? Per-gap?)
   - Scoring adjustments if needed

5. **Update Phase 8 summary template** (`assets/summary-template.md`) Actors invoked table.

### Example: CRITIC Role

```markdown
| Role | Question it answers | Non-negotiable constraint |
|---|---|---|
| CRITIC | What are the weaknesses in the current approach? | Must not be MAKER or VERIFIER; adversarial by design |
```

Binding: Only for DEEP/EXPLORATORY classes. Filled by `code-review-analysis` or fresh subagent with adversarial prompt.

---

## Adding a New Criterion Type

### When to Add a Criterion Type

A class of success condition not covered by existing evidence standards.

### Steps

1. **Add evidence standard** in `references/observe-verify.md` Section 2 table:
   ```markdown
   | Criterion type | Acceptable evidence |
   |---|---|
   | NEW_TYPE | <command/measurement/observation> |
   ```

2. **Add conversion example** in `references/goal-contract.md` Section 1:
   ```markdown
   | Vague | Checkable |
   |---|---|
   | "Make it NEW_TYPE" | <specific command with pass condition> |
   ```

3. **Update goal template** (`assets/goal-template.md`) with example criterion.

4. **Add verification checklist item** in `references/observe-verify.md` Section 5 if special handling needed.

### Example: ACCESSIBILITY Criterion Type

```markdown
| Criterion type | Acceptable evidence |
|---|---|
| Accessibility | `axe-core` report: 0 critical/serious violations on named routes; runner version; route list |
```

Conversion example:
```markdown
| "Make it accessible" | `axe-core --dir=dist` reports 0 critical/serious on /, /login, /dashboard |
```

---

## Adding a New Terminal State

### When to Add a Terminal State

A distinct loop outcome not represented by existing states.

### Steps

1. **Add to terminal states table** in `references/budgets-and-termination.md`:
   ```markdown
   | State | Trigger | Success? | Resumable | Required in summary |
   |---|---|---|---|---|
   | NEW_STATE | <condition> | Yes/No | Yes/No | <what summary needs> |
   ```

2. **Add brake check** (if triggered by a brake) in `references/budgets-and-termination.md` Section 1, maintaining order.

3. **Add to goal template** Terminal states in play list.

4. **Add summary section** in `assets/summary-template.md` for Next action.

5. **Update Phase 8 logic** in `SKILL.md` to emit this state.

### Example: PARTIAL_SUCCESS State

```markdown
| PARTIAL_SUCCESS | Minimum viable criteria met, stretch criteria outstanding | Partial | Yes | MVP criteria table + stretch criteria distance |
```
Use when: User defines "must-have" vs "nice-to-have" criteria; loop can terminate on MVP.

---

## Modifying the Scoring Heuristic

### Current Weights (from `skill-binding.md`)

```
Score = DomainMatch × 4 + RoleFitness × 3 + Specificity × 2 + TrustPrecedence × 1 + RedundancyPenalty × -3
```

### When to Modify

- New domain types need different weight emphasis
- Trust precedence tiers need adjustment
- Redundancy penalty too aggressive/not aggressive enough

### Process

1. **Document rationale** in this file with date and author.
2. **Update weights** in `references/skill-binding.md` Section 1.
3. **Test with historical binding decisions** — would the new weights have chosen better skills?
4. **Update version** in SKILL.md and CHANGELOG.md.

### Adding a New Signal

If a new signal should affect binding (e.g., "recent success rate of skill on similar tasks"):

1. Add column to scoring table with weight
2. Define how to compute the signal
3. Add to binding logic in Phase 2

---

## Extending Routing Tables

### Adding a Skill Reference

1. Verify skill is installable (`claude skill install` or local project)
2. Determine its primary domain and role fitness
3. Add row to appropriate table in `references/skill-binding.md` Section 3
4. **No licence action needed** — referencing by name is not redistribution
5. If skill has no licence file, note in `THIRD-PARTY-ATTRIBUTIONS.md` as "Ref / No-Bundle"

### Adding a New Domain Category

1. Add domain to MAKER table with preference-ordered skills
2. Add domain to PLANNER table if planning skills exist for it
3. Add domain to REMEDIATOR table for gap types specific to it
4. Update Phase 1 Comprehend domain list in `SKILL.md`

---

## Customising Artefact Formats

### Goal File Template (`assets/goal-template.md`)

**Add a section:**
```markdown
## New Section
<description>
<table or structured content>
```

**Modify existing section:** Update the template and the worked example.

**Validation:** Ensure Phase 3 in `SKILL.md` still produces valid goal files.

### Summary Template (`assets/summary-template.md`)

**Add a section:**
```markdown
## New Section
<required content>
```

**Modify conversational summary format** if new information should be lead.

### Ledger Format

The ledger format is defined in `references/observe-verify.md` Section 1. Changes require:
- Update ledger example
- Update Phase 5 Observe logic in `SKILL.md`
- Update Phase 6 Verify to read new fields
- Update Phase 8 summary to extract from new fields

---

## Adding a New Brake Check

### When to Add a Brake

A failure mode not caught by existing brakes that causes waste or incorrect termination.

### Steps

1. **Define the check** in `references/budgets-and-termination.md` Section 1 with:
   - Trigger condition
   - Terminal state (or action)
   - Rationale for order position

2. **Insert in brake order** — remember order matters (human/regression before budget)

3. **Implement in Phase 7** logic in `SKILL.md`

4. **Add to summary requirements** for the resulting terminal state

### Example: Cost Budget Brake

```markdown
### 0. Cost Budget → `COST_EXCEEDED` (runs FIRST)
Fire if estimated API cost > user-defined budget.
Checked before human gate because cost is objective and non-negotiable.
```

---

## Versioning & Compatibility

### Version Scheme

LES uses semantic versioning for the **skill package**:
- **MAJOR**: Breaking changes to goal file schema, terminal states, or phase order
- **MINOR**: New loop classes, roles, criterion types, brake checks (backward compatible)
- **PATCH**: Routing table updates, bug fixes, documentation

### Backward Compatibility Rules

- Goal files from v0.1.x must be readable by v0.2.x
- Terminal states never removed, only added
- Ledger format changes are additive (new fields optional)
- Summary format changes are additive

### Migration Guide Template

When releasing a MINOR/MAJOR version:

```markdown
## Migration from vX.Y to vX.Z

### Goal Files
- [ ] No changes needed / [ ] Run migration script: ...

### Ledger Files
- [ ] No changes needed / [ ] New fields added (optional)

### Summary Files
- [ ] No changes needed / [ ] New sections added

### Breaking Changes
- List any breaking changes with workarounds
```

---

## Testing Extensions

### Unit Tests for New Components

Each extension should have tests for:
- Binding logic (does new role/skill score correctly?)
- Brake checks (does new brake fire at right time?)
- Goal file validation (does new criterion type validate?)
- Terminal state emission (does new state produce correct summary?)

### Integration Test Scenarios

Test with real prompts that exercise the extension:
```bash
# Example test prompts
"make all e2e specs pass"                    # STANDARD, existing
"explore options for new architecture"       # EXPLORATORY (new class)
"verify accessibility on checkout flow"      # ACCESSIBILITY (new criterion)
```

### Regression Test Suite

Maintain a suite of goal files and expected terminal states to catch regressions in the core loop logic.

---

## Contribution Checklist

Before submitting an extension PR:

- [ ] Updates `references/` document for the extension point
- [ ] Updates `assets/` templates if format changed
- [ ] Updates `SKILL.md` Phase logic if flow changed
- [ ] Updates `CHANGELOG.md` with version bump
- [ ] Includes worked example in relevant documentation
- [ ] Respects licence policy (`references/licence-policy.md`) — no vendoring
- [ ] Passes validation: `npm run validate` (when available)
- [ ] Includes test scenario in PR description

---

## Extension Request Template

When requesting a new extension (issue or PR):

```
## Extension Request

**Type:** Loop Class / Role / Criterion Type / Terminal State / Brake / Routing / Other

**Problem:** What gap does this fill? What task currently cannot be expressed?

**Proposed Solution:** 
- Name:
- Parameters:
- Integration point:

**Impact on Core Guarantees:**
- Goal immutability: Unchanged / Modified (how?)
- Maker≠Verifier: Unchanged / Modified (how?)
- Evidence requirement: Unchanged / Modified (how?)
- Ratchet: Unchanged / Modified (how?)
- Summary requirement: Unchanged / Modified (how?)

**Backward Compatibility:** Fully compatible / Requires migration (describe)

**Testing:** How will this be tested?

**Licence Check:** Any third-party content bundled? (Must be NO)
```