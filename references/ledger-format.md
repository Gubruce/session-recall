# Ledger format

Hard rules and worked examples for `ledger.md`. The skill body is authoritative
for behavior; this file only pins the file format down.

## Why a file and not hot memory

Hot memory (`MEMORY.md`) is injected into every turn of every workspace and has a
small byte budget, so it gets compacted automatically. Session state there is
both pollution for unrelated work and fragile. The ledger lives on disk, is read
only on demand, and can be arbitrarily large.

## File shape

```md
# Ledger — E:\my-projects\web
<!-- slug: e~3A-my-projects-web | created: 2026-10-12 -->

## Earlier
- 2026-09-12 session-4c9c7fe8 | Split .env into per-env files (done) → archive/4c9c7fe8-....md

## 2026-10-12 15:20 session-cee14a5f | Build session-recall skill
- status: paused
- Goal: give this workspace cross-session recall
- Key facts: DSH loads workspace AGENTS.md automatically; skill descriptions must
  be ASCII/English or the catalog drops the skill
- Decisions: ledger file + explicit recall instead of hooks — DSH has none
- Artifacts: ~/.dsh/skills/session-recall/SKILL.md
- Open items: end-to-end test in a fresh session
- Next step: ask the user to open a new session and say "continue from last time"
- Do not repeat: putting full session state into MEMORY.md (gets compacted)
```

Rules:

- Newest block goes directly under the `## Earlier` section, so blocks read
  oldest-to-newest from top to bottom.
- One blank line between blocks. No trailing whitespace.
- Every path is absolute or workspace-relative and complete enough to open.
- `status:` is exactly `paused` or `done`. A `done` entry is never offered as a
  resume candidate unless the user asks for it by name.
- Dates are local time, `YYYY-MM-DD HH:mm`.

## Trimming

When a sixth full block appears, move the oldest full block to
`archive/<session-id>.md` verbatim, replace it in `ledger.md` with a one-line
pointer under `## Earlier`, and keep that pointer's first 60 characters of goal.

`archive/` is append-only and is only read when the user asks about older work.

## Slug edge cases

| Workspace path | Slug |
|---|---|
| `E:\my-projects\web` | `e~3A-my-projects-web` |
| `C:\Users\me\project` | `c~3A-users-me-project` |
| `/home/u/proj` | `-home-u-proj` |
| `E:\` | `e~3A` |

The drive colon is hex-escaped too (`:` → `~3A`), which is why the slug starts
with `e~3A-`. On DSH the same workspace path is mangled to
`--E-my-projects-web--` under `~/.dsh/sessions/` — same `~`-escapes, different
casing wrapper. Use that listing as the cross-check when a slug looks wrong.

## Fallback when the ledger is empty but work clearly happened

On DSH, compressed session transcripts are stored at:

```text
~/.dsh/sessions/<mangled-workspace-path>/<session-id>/session.v4.jsonl.zstd
```

They are zstd-compressed, so reading them is a deliberate, expensive last resort —
only when the user insists the work happened and the ledger is missing. Prefer
asking the user first. Never fabricate session history to fill the gap.

Other hosts have their own transcript stores (for example, JSONL files under a
per-project sessions directory). Treat any of them the same way: read-only,
user-consented, last resort — and cite what you actually read.

## Anti-patterns

- Rewriting a finished block to "clean it up" — history is append-only.
- Copying the current conversation into a block: only conclusions belong.
- One shared ledger for all workspaces: leaks project context across projects.
- Offering a resume without asking which session (the confirmation gate exists
  precisely because the ledger heading carries almost no context).
- Storing secrets, tokens, or credentials in a block.
