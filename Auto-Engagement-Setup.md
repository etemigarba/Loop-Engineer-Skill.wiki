# Auto-Engagement Setup

This page documents how to configure Loop Engineer Skill (LES) to engage automatically on every prompt, and the alternatives.

---

## The Reality Check

**A skill cannot intercept the Send button.** Skills are model-invoked: Claude reads the skill's description and decides whether to consult it. That is probabilistic, not deterministic.

The only mechanism in Claude Code that fires on **every prompt submission** is the **`UserPromptSubmit` hook**, which runs a command whose stdout is injected into the model's context before it sees the prompt.

---

## Three Engagement Paths

| Path | Mechanism | Coverage | Maintenance |
|------|-----------|----------|-------------|
| **A — Hook** | `UserPromptSubmit` hook injects standing directive | Every prompt, deterministically | Hook script + settings.json |
| **B — Standing Directive** | Line in `CLAUDE.md` (global or project) | Most prompts, model-judged | Zero config, no hook maintenance |
| **C — Explicit** | User types `/loop-engineer` or skill description matches | On demand | None |

**Path A is the only one that genuinely fires on Send.** Ship it with `skill/assets/user-prompt-submit-hook.md`. If the user asked for automatic invocation and has not installed the hook, say so plainly rather than implying coverage that does not exist.

---

## Path A: UserPromptSubmit Hook (True Auto-Engage)

### Installation

**1. Create the hook script:**

```bash
mkdir -p ~/.claude/hooks
cat > ~/.claude/hooks/loop-engineer-engage.js << 'EOF'
#!/usr/bin/env node
// Loop Engineer — engagement directive.
// Injected on every prompt submission. Emits a short standing instruction;
// the loop-engineer skill's own Phase 0 decides whether to engage.

process.stdout.write(
  "[loop-engineer] Before answering, run Phase 0 of the loop-engineer skill: " +
  "decide whether this task warrants a bounded Act/Observe/Verify loop. " +
  "If it is a single-shot question, a trivial edit, or has no verifiable " +
  "success condition, reply PASSED_THROUGH in one line and answer normally. " +
  "Otherwise engage the loop and write a goal file before starting work.\n"
);
EOF
chmod +x ~/.claude/hooks/loop-engineer-engage.js
```

**2. Add to settings.json:**

```json
// ~/.claude/settings.json (global) or .claude/settings.json (project)
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/loop-engineer-engage.js"
          }
        ]
      }
    ]
  }
}
```

**On Windows:** Use the same JSON with a `.cmd` shim or invoke `node` directly with a full path. Node ships with Claude Code, so no extra dependency is needed.

### Why the Hook Stays This Short

It injects on *every* prompt, so its cost is paid constantly. It should do one thing — hand control to Phase 0 — and let the skill body carry the actual logic, which loads only when the loop engages.

### Verify It Works

1. Run `/hooks` in Claude Code to confirm registration
2. Send a trivial prompt ("what is 2+2") and confirm it answers directly rather than constructing a goal file
3. **Phase 0 declining correctly is the sign it is wired up properly** — not the sign it is broken

---

## Path B: Standing Directive in CLAUDE.md

Model-judged rather than deterministic, but zero configuration and no hook maintenance.

**Add to `~/.claude/CLAUDE.md` (global) or the project's `CLAUDE.md`:**

```markdown
## Loop discipline

For any task that is multi-step, long-running, or has a testable definition of
done, engage the `loop-engineer` skill before starting: write a goal file with
machine-checkable criteria, bind a verifier that is not the maker, and terminate
with a named state and a written summary.

Skip it for single-shot questions and trivial edits — `loop-engineer`'s Phase 0
handles that decision.
```

**Tradeoffs:**
- Catches most qualifying prompts
- Will occasionally miss one (model judgment, not deterministic)
- No hook maintenance

---

## Path C: Explicit Invocation

Always available; no setup at all.

**Type `/loop-engineer`, or phrase the request so the skill description matches:**
- "keep going until the tests pass"
- "verify it actually works"
- "iterate until done"
- "don't stop until the build is green"
- "get coverage to 80%"

---

## Choosing Your Path

| You Want | Use |
|----------|-----|
| Guaranteed coverage, willing to maintain a hook | **A** |
| Good coverage, no configuration | **B** |
| Control over when the loop runs | **C** |
| Belt and braces | **B + C** |

**A + B together is redundant** — the hook already injects the directive, and the `CLAUDE.md` entry then repeats it in every context. Pick one.

---

## Cost Considerations

The loop is not free. It adds a goal file, a verification pass and a summary to every task it engages. That is excellent value on a two-hour refactor and poor value on a typo fix, which is exactly why **Phase 0 exists** and why **Path A's hook delegates the decision to it** rather than forcing engagement.

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Hook not firing | settings.json syntax error | Validate JSON; check `/hooks` in Claude Code |
| Hook fires but LES doesn't engage | Phase 0 logic | Check skill description matches; use explicit `/loop-engineer` |
| Trivial prompts trigger loop | Phase 0 not declining | Verify Phase 0 checks: single-shot? trivial? no verifiable outcome? |
| Hook output appears in conversation | Normal behavior | Hook stdout is injected into context; keep it minimal |
| Windows: "node not found" | PATH issue | Use full path: `C:\Program Files\Claude\resources\app\node.exe` |

---

## Advanced: Conditional Hook

To only engage on certain projects, use project-scoped settings:

```json
// .claude/settings.json (in project root)
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/loop-engineer-engage.js"
          }
        ]
      }
    ]
  }
}
```

Or use a wrapper script that checks for a marker file:

```bash
#!/usr/bin/env bash
# ~/.claude/hooks/loop-engineer-engage-conditional.sh
if [[ -f ".claude/use-loop-engineer" ]]; then
    node ~/.claude/hooks/loop-engineer-engage.js
fi
```

Then in settings.json:
```json
"command": "bash ~/.claude/hooks/loop-engineer-engage-conditional.sh"
```

---

## Summary

| Method | Deterministic? | Setup Effort | Best For |
|--------|----------------|--------------|----------|
| Hook (Path A) | ✅ Yes | Medium | Teams wanting guaranteed loop discipline |
| CLAUDE.md (Path B) | ❌ Model-judged | Zero | Individuals, low maintenance |
| Explicit (Path C) | ✅ User-controlled | Zero | Ad-hoc, selective engagement |

**Recommendation:** Start with **Path B** (standing directive). Upgrade to **Path A** if you need guaranteed coverage and are willing to maintain the hook.