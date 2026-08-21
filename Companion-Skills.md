# Companion Skills

LES sits **above** workflow skills, binding them as actors rather than competing with them. This page documents the primary companion skills and how they integrate with LES.

---

## Core Companion Skills (User-Authored)

These are the work of Professor Etemi Joshua Garba and carry no third-party restriction. They are **required for full LES function** in their respective domains.

| Skill | Role(s) | Description |
|-------|---------|-------------|
| `/systematic-implementation` | MAKER, PLANNER | Full SDLC pipeline — research, plan, TDD implement, review, gated commit |
| `/debug-and-fix-bugs` | MAKER, REMEDIATOR | Domain skill for correctness — failing tests, defects, regressions |
| `/production-ready-workflow` | MAKER, REMEDIATOR | Production hardening — mock data, placeholders, dead UX, observability |
| `/frontend-ui-ux-designer` | MAKER, REMEDIATOR | Visual/UX criteria — design system compliance, accessibility, token drift |

### Integration Pattern

```
LES (control loop)          Companion Skill (domain work)
─────────────────────       ──────────────────────────
Phase 3: Goal file    →     Binds as MAKER/REMEDIATOR
Phase 4: Act          →     Executes domain work
Phase 5: Observe      →     Reports changes via native tools
Phase 6: Verify       →     LES verifies against goal criteria
Phase 7: Remediate    →     Binds as REMEDIATOR for gaps
```

**Key principle:** If a companion skill runs its own bounded internal pass, LES lets it finish, then verifies its output against the goal file **once**. No double-looping.

---

## Verification Skills (Third-Party)

These provide the **independent verification** that makes LES trustworthy. Install for full capability.

| Skill | Source | Role | Best For |
|-------|--------|------|----------|
| `verification-before-completion` | obra/superpowers | VERIFIER | General done-means-done gate (default) |
| `test-master` | jeffallan/claude-skills | VERIFIER | Test suite health, coverage criteria |
| `webapp-testing` | skillcreatorai/ai-agent-skills | VERIFIER | Live browser behaviour, rendered state |
| `playwright-cli` | microsoft/playwright-cli | VERIFIER | E2E specs |
| `playwright-best-practices` | currents-dev/playwright-best-practices-skill | VERIFIER | Playwright patterns |
| `code-review-analysis` | aj-geddes/useful-ai-prompts | VERIFIER | Code quality, review criteria |
| `security-review` | getsentry/skills | VERIFIER | Security criteria |
| `secure-code-guardian` | jeffallan/claude-skills | VERIFIER/REMEDIATOR | Security findings |
| `variant-analysis` | trailofbits/skills | REMEDIATOR | "More instances of this bug?" |
| `differential-review` | trailofbits/skills | VERIFIER | Change-diff review |

### Deterministic Commands (Strongest Verifiers)

These **always outrank skills** as Verifiers because they cannot rationalise:

```bash
# Test runners
npm test -- --run
pytest -q
cargo test
go test ./...

# Type checkers
tsc --noEmit
mypy src/

# Linters
eslint . --max-warnings 0

# Security scanners
semgrep --config=security-critical src/
gitleaks detect --source=.
pip-audit

# Performance
k6 run script.js

# Visual regression
npx chromatic --only-changed
npx playwright test --grep=visual
```

**Usage in goal file:**
```markdown
| C1 | All tests pass | `npm test -- --run` | exit 0, 0 failures | PENDING | — |
```

---

## Observation Skills

| Skill | Source | Role | Purpose |
|-------|--------|------|---------|
| `task-observer` | rebelytics/one-skill-to-rule-them-all | OBSERVER | Progress auditing against stated objective |
| `graphify` | safishamsi/graphify | OBSERVER | Codebase structure, blast-radius of changes |
| `planning-with-files` | othmanadi/planning-with-files | OBSERVER | Reading plan/state files from earlier phases |
| `handoff` | mattpocock/skills | OBSERVER | Capturing state at session boundary |

**Native tools often preferred for observation:**
- `git status`, `git diff --stat` — what changed (cheaper, more reliable)
- Build output, test output, logs — factual evidence

---

## Remediation Skills (By Gap Type)

| Gap Type | Primary Bind | Fallback |
|----------|--------------|----------|
| Failing test / wrong behaviour | `/debug-and-fix-bugs` | `systematic-debugging`, `debugging-wizard` |
| Mock data, placeholders, dead UX | `/production-ready-workflow` | — |
| Visual or UX criterion unmet | `/frontend-ui-ux-designer` | `impeccable` |
| Security finding | `secure-code-guardian` | `software-security` |
| Bug class recurs elsewhere | `variant-analysis` | — |
| CI/pipeline failure | `ci-cd-pipeline-builder` | `devops-engineer` |
| Missing tests | `test-driven-development` | — |
| Task too large for one Maker | `subagent-driven-development` | `dispatching-parallel-agents` |
| Prompt/brief is the problem | `prompt-optimizer` | — |

---

## Planning Skills (DEEP Class Only)

| Skill | Source | Purpose |
|-------|--------|---------|
| `writing-plans` | obra/superpowers | Written plan precedes work |
| `spec-driven-development` | addyosmani/agent-skills | Spec/PRD before code |
| `architecture-designer` | jeffallan/claude-skills | System shape undecided |
| `feature-forge` | jeffallan/claude-skills | Feature shape undecided |
| `planning-with-files` | othmanadi/planning-with-files | Plan persists across sessions |
| `brainstorming` | obra/superpowers | Direction genuinely open |

---

## Skills Deliberately NOT Bound as Loop Actors

These overlap LES's own function. Binding them creates nested or competing loops.

| Skill | Why Not |
|-------|---------|
| `autonomous-loops`, `autonomous-agent-harness` | Same layer as LES — loop inside a loop |
| `agent-workflow`, `ruflo` | Alternative orchestrators; pick one per session |
| `gsd`, `vibe-coding` | Competing overall workflow philosophies |
| `using-superpowers`, `find-skills` | Meta/discovery — used as tool in Phase 2, not bound as actor |
| `caveman`, `karpathy-guidelines`, `everything-claude-code-conventions` | Style/convention layers; shape output, don't fill roles |

**If user explicitly asks for one of these instead, stand down.** Two orchestrators in one session is worse than either alone.

---

## Dependency Installation Commands

### Core Verification
```bash
claude skill install obra/superpowers
claude skill install jeffallan/claude-skills
claude skill install skillcreatorai/ai-agent-skills
```

### Observation
```bash
claude skill install rebelytics/one-skill-to-rule-them-all
```

### Frontend/UI
```bash
claude skill install nextlevelbuilder/ui-ux-pro-max-skill
claude skill install pbakaus/impeccable
claude skill install leonxlnx/taste-skill
claude skill install shadcn/ui
```

### Testing/Quality
```bash
claude skill install microsoft/playwright-cli
claude skill install currents-dev/playwright-best-practices-skill
claude skill install aj-geddes/useful-ai-prompts
claude skill install getsentry/skills
claude skill install trailofbits/skills
```

### DevOps
```bash
claude skill install alirezarezvani/claude-skills
claude skill install affaan-m/everything-claude-code
claude skill install mattpocock/skills
claude skill install safishamsi/graphify
```

### Planning/Meta
```bash
claude skill install addyosmani/agent-skills
claude skill install othmanadi/planning-with-files
claude skill install vercel-labs/skills
claude skill install ruvnet/ruflo
claude skill install refoundai/lenny-skills
claude skill install ctsstc/get-shit-done-skills
claude skill install szkocot/andrej-karpathy-skills
claude skill install juliusbrussee/caveman
claude skill install garrytan/gstack
claude skill install daffy0208/ai-dev-standards
claude skill install madteacher/mad-agents-skills
claude skill install heygen-com/hyperframes
claude skill install mblode/agent-skills
claude skill install cosai-oasis/project-codeguard
```

---

## Minimum Viable Setup

For basic operation, only these are strictly needed:

```bash
# 1. Install LES itself
git clone https://github.com/etemigarba/Loop-Engineer-Skill.git
cd Loop-Engineer-Skill
./install.sh

# 2. At minimum, have a deterministic verifier available:
#    - npm test / pytest / cargo test / go test (native commands)
#    - OR install: claude skill install obra/superpowers

# 3. For observation, native tools work: git diff --stat, build output, test output
```

---

## Version Compatibility

| LES Version | Compatible Skill Catalogues |
|-------------|----------------------------|
| 0.1.x | All skills listed above as of August 2026 |

LES uses **semantic binding** — it reads the available skills list at runtime and scores them. New skills that match the routing table patterns will be automatically discovered and bound without LES updates.

---

## Licence Compliance

See `skill/THIRD-PARTY-ATTRIBUTIONS.md` and `skill/references/licence-policy.md` for the full audit. Key points:

- **LES bundles nothing** — all third-party skills are referenced by name only
- **Reference ≠ redistribution** — no licensing event occurs
- **Six sources are licence-incompatible for bundling** but fully usable as runtime references:
  - anthropics/skills (no licence)
  - remotion-dev/skills (no licence)
  - trin-zenityx/21st-dev-builder-v2 (no licence)
  - szkocot/andrej-karpathy-skills (no licence)
  - ctsstc/get-shit-done-skills (no licence on derivative)
  - trailofbits/skills (CC-BY-SA-4.0 ShareAlike)
- **MIT release is clean** — no inherited obligations