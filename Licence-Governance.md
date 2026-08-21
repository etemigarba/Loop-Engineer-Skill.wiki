# Licence Governance

This page documents the licensing model, third-party attributions, and governance rules for Loop Engineer Skill (LES).

---

## LES Licence

**MIT License** — Copyright (c) 2026 **Professor Etemi Joshua Garba**

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Free to use, modify, distribute, sublicense, and sell.** No explicit permission required.

---

## The Critical Distinction: Reference vs. Bundle

LES is **reference-only by design**. This distinction governs everything:

| Action | Is it a licensing event? | Why |
|--------|-------------------------|-----|
| **Referencing** — naming an installed skill so the agent invokes it at runtime | **No** | No copyrighted content is copied or redistributed. A skill name in a routing table is a fact about the user's environment, like a command name. |
| **Bundling / vendoring** — copying a skill's `SKILL.md`, prose, prompts, scripts or assets into the LES package | **Yes** | LES then redistributes someone else's copyrighted work and inherits their terms. |

**LES is reference-only by design.** The architecture — a god-skill orchestrating installed skills — makes this the natural and correct choice, not a compromise. It also means:
- LES stays MIT with no inherited obligations
- LES stays current: a referenced skill improves when its author improves it, while a vendored copy rots

---

## Third-Party Skills Audit

Every skill in the routing table (`skill/references/skill-binding.md`) is **referenced by name only**. No `SKILL.md`, prose, prompt, script or asset from any third party is copied into this package.

### Licence Compatibility Summary

| Licence Class | Reference | Bundle | Obligations if Bundled |
|---------------|-----------|--------|------------------------|
| MIT, ISC, BSD | ✅ Yes | ✅ Yes | Preserve copyright + licence text |
| Apache-2.0 | ✅ Yes | ✅ Yes | Preserve licence, `NOTICE`, state changes; patent grant applies |
| CC-BY-4.0 | ✅ Yes | ✅ Yes | Attribution + licence notice; bundled portion stays CC-BY |
| **CC-BY-SA-4.0** | ✅ Yes | ❌ **No** | ShareAlike would force LES to CC-BY-SA — incompatible with MIT |
| **GPL / AGPL** | ✅ Yes | ❌ **No** | Copyleft; would relicense the package |
| **No licence file** | ✅ Yes | ❌ **No** | All rights reserved — needs explicit written permission |

### Sources Requiring Explicit Permission Before Bundling

Five repositories publish **no licence file**. Under default copyright, all rights are reserved: public availability and an install command are not a grant to redistribute.

| Source | Skills Affected | Recommendation |
|--------|-----------------|----------------|
| anthropics/skills | `frontend-design`, `skill-creator`, `webapp-testing`, `web-artifacts-builder` | **Reference only.** Do not bundle. |
| remotion-dev/skills | `remotion-best-practices` | **Reference only.** Do not bundle. |
| trin-zenityx/21st-dev-builder-v2 | `21st-dev-builder-v2` | **Reference only.** Do not bundle. |
| szkocot/andrej-karpathy-skills | `karpathy-guidelines` | **Reference only.** Do not bundle. |
| ctsstc/get-shit-done-skills | `gsd` | **Reference only.** Do not bundle. Upstream MIT does not flow through. |

### Licence-Incompatible for Bundling

| Source | Skills Affected | Recommendation |
|--------|-----------------|----------------|
| trailofbits/skills | `variant-analysis`, `differential-review` | **Reference only.** CC-BY-SA-4.0 ShareAlike would relicense LES. No permission can make this MIT-compatible short of a separate grant from Trail of Bits. |

**None of the above is excluded from LES's routing table.** All remain fully usable as bound actors, because LES invokes installed skills rather than redistributing them. The restriction is on bundling only — which LES does not do.

---

## Governance Rules for Contributors

See `skill/references/licence-policy.md` for the complete policy. Summary:

1. **Do not vendor third-party skill content into this package.** Reference it.
2. If a routing entry needs explanation, **write it in your own words.** Do not paste the upstream skill's prose, prompts, or tables.
3. Adding a *new* reference to an installed skill requires **no licence action** — add the row and move on.
4. Bundling anything at all requires all of: a licence check, an entry in `THIRD-PARTY-ATTRIBUTIONS.md`, the upstream licence text preserved verbatim, and — for Apache-2.0 — a `NOTICE` file and a statement of changes.
5. **Never bundle content under a ShareAlike licence** (CC-BY-SA, GPL, AGPL). It would force LES itself onto a copyleft licence and break the MIT release.
6. **Never bundle content from a repository with no licence file.** No licence means all rights reserved; redistribution requires the author's explicit written permission, which is not implied by public availability or by the repository offering an install command.

---

## Attribution Notices

Required only if content is ever bundled in a future version. As of this release, nothing is bundled and no notice is triggered.

```
This product references, but does not redistribute, third-party Claude Code
skills installed independently by the user. Skill names appearing in the routing
tables are identifiers for locally installed software and are the property of
their respective authors.

CC-BY-4.0 sources (attribution required if bundled):
  - task-observer — rebelytics/one-skill-to-rule-them-all — CC-BY-4.0
  - software-security — cosai-oasis/project-codeguard — CC-BY-4.0

Apache-2.0 sources (NOTICE and statement of changes required if bundled):
  0xbigboss/claude-code · shubhamsaboo/awesome-llm-apps · pbakaus/impeccable ·
  nexu-io/open-design · safishamsi/graphify · getsentry/skills ·
  vercel-labs/agent-browser · heygen-com/hyperframes · microsoft/playwright-cli
```

---

## User-Authored Skills

The following skills are the work of **Professor Etemi Joshua Garba** and carry no third-party restriction:

- `/systematic-implementation`
- `/debug-and-fix-bugs`
- `/production-ready-workflow`
- `/frontend-ui-ux-designer`

These are referenced in LES's routing tables and can be bundled if desired (they share the same copyright holder).

---

## Audit Process

Licences verified against each repository's `LICENSE` file on **19 August 2026**.

**Licences change** — re-verify before any release that adds bundled material.

Audit process:
1. Check each repository's `LICENSE` file (or root for licence statement)
2. Classify per the compatibility table above
3. Update `THIRD-PARTY-ATTRIBUTIONS.md` and `references/licence-policy.md`
4. If bundling: preserve licence text, create `NOTICE` for Apache-2.0, record in `THIRD-PARTY-ATTRIBUTIONS.md`

---

## FAQ

### Q: Can I use LES commercially?
**A:** Yes. MIT licence permits commercial use, modification, distribution, sublicensing, and selling. No permission required.

### Q: Can I bundle a third-party skill into my fork of LES?
**A:** Only if the skill's licence permits it (MIT, Apache-2.0 with NOTICE, CC-BY). Never bundle CC-BY-SA, GPL, AGPL, or no-licence content. You must preserve their licence text and follow their terms. See `references/licence-policy.md`.

### Q: What if a skill I want to reference has no licence file?
**A:** You can **reference it** (add to routing table) — that's not a licensing event. You **cannot bundle it** without the author's explicit written permission.

### Q: Does referencing a skill create a derivative work?
**A:** No. A skill name in a routing table is a fact about the user's environment (like a command name). No copyrighted content is reproduced.

### Q: Can I redistribute LES with my own modifications?
**A:** Yes, under MIT. If you add bundled third-party content, you must comply with their licences. The cleanest approach: stay reference-only like upstream LES.

### Q: What if Trail of Bits relicences `variant-analysis` to MIT?
**A:** Re-verify at next release. If licence changes to MIT-compatible, update `THIRD-PARTY-ATTRIBUTIONS.md` and bundling becomes permissible (with attribution).

---

## Compliance Checklist for Releases

Before any release that adds bundled material:

- [ ] Licence check performed on all new bundled content
- [ ] `THIRD-PARTY-ATTRIBUTIONS.md` updated with new entries
- [ ] Upstream licence text preserved verbatim in `licences/` directory
- [ ] For Apache-2.0: `NOTICE` file created/updated with required attributions
- [ ] Statement of changes recorded for Apache-2.0 sources
- [ ] No CC-BY-SA, GPL, AGPL, or no-licence content bundled
- [ ] MIT licence header present on all new files
- [ ] `CHANGELOG.md` notes any licence-relevant changes

---

## Contact

For licensing questions: **Professor Etemi Joshua Garba** — [GitHub](https://github.com/etemigarba)

*This audit is a good-faith engineering assessment based on the licence files published by each repository at the date stated. It is not legal advice.*