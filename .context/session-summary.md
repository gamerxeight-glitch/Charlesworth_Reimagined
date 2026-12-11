# Charlesworth University v2 — Session Summary

## What we accomplished

This session audited the v1 bot (card, lorebook, script, opening message) and planned the v2 upgrade. All findings and plans are in the repo on main.

### Key discoveries

1. **The v1 script never reached the model.** It added everything to `context.system_prompt`, which JanitorAI doesn't send to the LLM. Only `personality`, `scenario` and `example_dialogs` are sent. The bot worked because the card and lorebook were solid, but the "Advanced Script Engine" with all its event logic, header rules and footnote checks was never in context.

2. **Token cost was ~20k per turn.** 24 of 26 lorebook entries were `constant`, loading ~16k tokens every reply. The eight character profiles (with height, weight, measurements, three cars each) always loaded in full even when one character was in the scene.

3. **The header countdown held up until chats got long.** It's the bot's signature feature. In v2, the script will calculate it from a calendar plus saved state, so it stays accurate at message 3 or 900.

4. **Footnotes broke in two ways:** characters appeared in the scene and in a footnote at once, and footnotes turned into full narration instead of cutaways. The script will work out who is where and supply short seeds the model only rewrites as one line.

### Files in the repo

- `AUDIT.md` — every finding, numbered (S1, L2, O1…) and rated by severity
- `PLAN.md` — four-phase upgrade plan (content → openings → scripts/lorebook → card), decisions log, open questions
- `Rewrites/1stLayer_Theworld.md` — new world-building: four founding families + the fifth mystery, emerging families, nine districts, four seasons (including Rain), OUL structure, grounded daily rules
- `Source/` — the original v1 files (card, lorebook, script, opening, public bio)

### Decisions made

- v2 rebuilds the script from scratch. The script calculates; the model writes.
- The header (with event countdowns) is calculated by the Director script every turn.
- Footnotes rebuilt on scene-presence tracking plus a rotating seed pool.
- Male and Female POV via alternate greetings. No women's soccer team.
- Two new main characters: Felix Davenport (British male, trust holder family, anti-Marcus) confirmed; female main still open.
- Original vs New founding families concept confirmed.
- Work order: content first (profiles, plot, events, calendar), then opening messages, then scripts/lorebook, then card.
- File-based workflow: author writes material in `Rewrites/` or `content/`, Kiro reviews file by file.

### Open for the next session

1. Felix Davenport full profile (name confirmed, details still open: what "outlaw" means, his seat in Hall A, whether he plays soccer)
2. The new female main (archetype, name, profile)
3. Rewrites of the eight original character profiles
4. Female POV opening event path (shortlist: cheer tryouts, Cotillion, Victoria's Gala committee, Isabella's Exhibition, Kings' Box, B&L Club pitch competition)
5. Plot arcs and event calendar
6. Footnote seed pool

### Technical context (for another agent)

**JanitorAI Scripts:**
- Run once per AI reply, before the model generates.
- Have access to `context.chat` (read-only: `last_message`, `last_messages`, `message_count`) and `context.character` (writable: `personality`, `scenario`, `example_dialogs`).
- Only those three writable fields reach the model. Everything else is accessible to the script but ignored.
- Should start with `"use worker";` for ES6+ support.
- State persistence: the script tells the model to copy a coded token into its reply; next turn the script reads it back from chat history.
- Keyword matching: currently substring-based (causes false triggers). v2 will use whole-word matching with exclusions.

**ScriptsandGuides system:**
- Lore loader engine: entries load only when trigger words appear, ranked by priority, capped by budget.
- Director script: runs last, owns the header and checkpoint, tracks time/day/standings.
- Universal scripts in `ScriptsandGuides/universal/` are fill-in-the-blank templates, pre-validated.
- Each has an "EDIT ONLY THIS" config and a "LEAVE ALONE" engine.

**Key principle from learnings:**
Never reference "scripts" or injection mechanics in model-facing text. The LLM has no concept of how it's built. Write all instructions as facts and directives. Keep mechanism-talk in code comments only. Don't leak hidden plot threads into permanent context.

### Where the work lives

- Repo: https://github.com/gamerxeight-glitch/Charlesworth_Reimagined
- Branch: main (audit and plan merged)
- Working folders: `Rewrites/` for new content, `Source/` for v1 reference

### How to continue

Just read `PLAN.md`, `AUDIT.md` and `DECISIONS.md` in the repo. `DECISIONS.md` (2026-12-12) supersedes older notes here where they disagree, for example the mains are now sophomores at a three-year university, and the female main is Quinn Hearst. The author will add files to `Rewrites/` or `content/` as they finish sections. Review each file against the audit findings it addresses and the phase 1 checklist in the plan.

