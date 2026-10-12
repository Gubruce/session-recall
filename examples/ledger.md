# A sample ledger, showing what a live one looks like.
# Real ledgers live at ~/.dsh/session-recall/state/<slug>/ledger.md
# and are never committed to this repository.

# Ledger — E:\my-projects\web
<!-- slug: e~3A-my-projects-web | created: 2026-10-12 | one workspace can hold several projects: always read the thread name in a block header -->

## Earlier
- 2026-09-12 session-4c9c7fe8 | Split .env into per-env files (done) → archive/4c9c7fe8.md

## 2026-10-12 15:20 session-cee14a5f | session-recall: build cross-session memory
- status: paused
- Goal: give this workspace cross-session recall without polluting unrelated conversations
- Key facts:
  - The workspace root's AGENTS.md is injected automatically each turn and hot-reloads; that is the only per-workspace automatic channel here.
  - Skill frontmatter descriptions must be ASCII, or the catalog drops the skill silently.
- Decisions:
  - State goes in an on-disk ledger, not hot memory — hot memory is byte-budgeted and gets compacted.
  - Recall stays explicit (skill + ledger) because there is no session-start hook to hang it on.
  - Every resume goes through a confirmation gate: one workspace often holds several projects.
- Artifacts: ~/.dsh/skills/session-recall/SKILL.md, references/ledger-format.md
- Open items:
  - Verify in a fresh session that the gate reports the right candidate and then stops.
  - Decide whether to publish the skill.
- Next step: open a new session, say "continue from last time", and check the gate's wording.
- Do not repeat: putting full session state into hot memory (compacted, and cross-workspace pollution).
