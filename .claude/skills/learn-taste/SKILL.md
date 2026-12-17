---
name: learn-taste
description: Turn this session's design corrections into rules with their why, so the next session doesn't repeat the mistake. Reads explicit corrections, silent edits, repeated nudges and rejections; filters out one-offs; proposes each rule at the right level with where it goes (DESIGN_MAP.md → Don'ts or Tokens, CLAUDE.project.md, or a project slop-scan check), then stops. Writes only what the user approves and never changes component code.
user-invocable: true
disable-model-invocation: true
---

# Learn Taste

## Core Rule

**Every correction is taste the agent didn't have.** If it isn't written down,
the next session makes the same mistake and the user corrects it again. Find
the corrections, turn each into a rule with its reason, propose them, and
**stop**. Write only what the user approves.

## Hard Rules

1. **Only the user's taste.** Every rule traces to something the user said, edited or confirmed. Never add a rule because it seems like good practice; your taste is what they were correcting.
2. **Never invent a why.** If the user gave no reason, propose one marked *inferred* and get it confirmed. A wrong why gets extended to cases it doesn't fit.
3. **Propose, then stop.** A wrong rule repeats in every future session, just like the mistake would have.
4. **A check beats a sentence.** If a violation can be matched in code (a banned value, a raw hex instead of a token, a forbidden property), propose a project check as well as the rule. A sentence in a long file gets skipped; a check runs on every edit.
5. **Write for an agent that wasn't here.** No "like we discussed". Name the class of component, the value, the token, the file.
6. **Kit files are not the project's.** `agent_docs/`, `CLAUDE.md` and the kit hooks are replaced on upgrade. Project rules go in project-owned files (below). A rule that should hold in every project is a proposal for the kit's `agent_docs/slop-signs.md`, not an edit to it.

## Steps

### 1. Collect corrections
Read the conversation from the first turn (and earlier session transcripts if the user names them). Look for five signals:

| Signal | Example | What it tells you |
|---|---|---|
| Explicit correction | "No, a soft shadow, not a border" | The rule, often with the why |
| Silent edit | The user changed `duration: 400` to `200` in a file you wrote | Their value is the rule. Find these in file-changed notices or by diffing against what you wrote |
| Repeated nudge | "Smaller." → "Still too big." → "Ok" | Record where they landed, not the steps |
| Revert or rejection | "Undo that", picking set B, deleting what you added | What not to do; the why is usually missing |
| Confirmed non-obvious choice | "Yes, keep the icon outside the button" | Only if a fresh agent would plausibly do otherwise |

Capture the user's words (or the diff), what you did, what they wanted, and any reason. Skip functional bugs, one-screen content ("the headline says Pricing") and corrections to your reading of the task.

### 2. Filter
- **Would a fresh agent building a different component here make the same mistake?** No → skip it as a one-off.
- **Does `DESIGN_MAP.md` or `CLAUDE.project.md` already say it?** If it says the same thing, the rule failed: rewrite it stricter (a number, a token, "never") instead of duplicating it. If it contradicts, show both and let the user pick.
- **Does it change Character, World, Signature or the palette?** That's a direction change and needs `/direction` and the user's approval, not a Don't.
- **Can a violation be matched in code?** Then it's also a check candidate.

### 3. Pick the level and the why
Choose the narrowest level that would have prevented the mistake on the next, different component:

| Level | Example | Verdict |
|---|---|---|
| Instance | "The pricing card gets a shadow, not a border" | Too narrow |
| Class | "Raised surfaces (cards, popovers, menus) use `--shadow-raised`, never a solid border" | Write this |
| Universal | "Never use borders" | Too broad: breaks inputs, dividers, tables |

The same correction on two different components is evidence for the class level. Write it strictly with this project's values and tokens: "always" or "never", not "prefer". Soften only if the user framed it as a preference. Then the why: the user's words if they gave one, otherwise a candidate marked *inferred*.

Self-test: read only the rule and its why, then picture the original task. Could an agent that knows nothing else still produce the wrong version? Then add the value, token or exception.

### 4. Decide where it goes

| Kind of rule | Where |
|---|---|
| A visual rule that should hold here ("never…", a forbidden value) | `DESIGN_MAP.md → Don'ts` |
| A value the user settled (a duration, a radius, a shadow) | `DESIGN_MAP.md → Tokens`, plus a Don't if the wrong value is tempting |
| A working convention (where tokens live, which library, how to screenshot) | `CLAUDE.project.md → Conventions` |
| Matchable in code | A line in `.claude/hooks/project/slop-patterns.txt` (below), plus the rule itself |
| Should hold in every project | A proposed addition to the kit's `agent_docs/slop-signs.md`, reported to the user |

Entry format in `DESIGN_MAP.md → Don'ts`:
```md
- **Raised surfaces (cards, popovers, menus) use `--shadow-raised`, never a solid border.**
  Why: a solid border looks flat and heavy; the shadow separates the surface in both themes.
  <!-- 2026-12-17: "no, a soft shadow, not a border" -->
```
The comment keeps the date and the user's words, so a later conflicting correction shows which rule is newer.

**Project checks.** `slop-scan.sh` also reads `.claude/hooks/project/slop-patterns.txt` (kit upgrades never touch it). One check per line: a Python regex, a tab, then the message. Lines starting with `#` are comments:
```
# 2026-12-17: "no solid borders on cards"
\bborder-(gray|zinc|slate)-\d{3}\b	solid grey border on a surface (use --shadow-raised; DESIGN_MAP.md → Don'ts)
```
It warns on edited UI files like the kit's own checks; it never blocks.

### 5. Report and stop

**Rules to add**
| # | You said | Rule | Why | Where |
|---|---|---|---|---|
| 1 | "no, a soft shadow, not a border" | Raised surfaces use `--shadow-raised`, never a solid border | Borders look flat; the shadow works in both themes | DESIGN_MAP.md → Don'ts |
| 2 | Changed `duration: 400` → `200` in `Dropdown.tsx` | Dropdowns open in 200ms | *inferred:* 400ms felt slow on something opened many times a day | DESIGN_MAP.md → Tokens |

The rows show the format; they are not rules to reuse. Then, omitting empty parts:
- **Needs your answer**: each *inferred* why and each unclear level, one line with your recommendation.
- **Conflicts**: the existing rule, the new correction, and which you'd keep.
- **Make it a check**: the exact pattern line, and how many places it would flag in the current code.
- **For every project**: proposals for the kit's `slop-signs.md`.
- **Skipped**: one line each, so the user can override.

Close with: "Say `write all` or `write 1, 3`, and answer the questions above." If the session had no taste corrections, say so in one line; that's a good result.

### 6. Write on approval
Write only the approved items and show the diff. For a check, add the pattern and run it over the codebase (`grep -rnE`). If it flags existing code, report the count and ask whether to fix it; never change component code without asking.

## Variants
- `/learn-taste`: this session, stop at the report.
- `/learn-taste <sessions>`: also read the named or most recent N transcripts.
- `/learn-taste prune`: read `DESIGN_MAP.md → Don'ts`, `CLAUDE.project.md` and the project patterns; propose merges, fixes for contradictions and stricter wording. Same propose-then-stop rule.
