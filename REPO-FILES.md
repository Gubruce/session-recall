# Cross-session recall skill for agent CLIs (DSH / Claude Code)

A portable Agent Skill that gives a coding agent memory **across sessions**,
scoped per workspace, for hosts that expose no session-start hook.

- `SKILL.md` — the skill itself (recall procedure, the mandatory confirmation
  gate, the ledger write rules)
- `references/ledger-format.md` — ledger schema, slug rules, archive trimming,
  anti-patterns
- `examples/AGENTS.md.example` — the workspace trigger block to paste into a
  workspace's `AGENTS.md` / `CLAUDE.md`
- `examples/ledger.md` — a sample of what a live ledger looks like
- `README.md` — install, usage, design rationale, limitations
