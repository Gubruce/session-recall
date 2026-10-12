# session-recall

**Cross-session memory for agent CLIs that have no session-start hook.**

给「没有 session-start 钩子」的 agent CLI 用的跨会话记忆技能。

---

## The problem

Agent CLIs forget. Close the window, open a new one, and the agent has no idea
what you were doing — what was decided, what was verified, what is still broken,
and which experiments already failed. Existing tools in this space
(claude-mem, and most session-memory skills) solve it by hooking host events or
by parsing the host's session transcripts. That works on hosts that expose those
things. On a host that exposes **neither**, there is nothing to hook and nothing
to index.

## The approach

Two channels, deliberately separate:

| Channel | Holds | Read when |
|---|---|---|
| **Ledger file** on disk | The full state: goal, verified facts, decisions and why, artifacts, open items, next step, dead ends | On demand, only when the user asks to continue |
| **Workspace `AGENTS.md`** | One navigation pointer: "if the user asks to continue earlier work, load this skill" | Automatically, at startup, per workspace |

Nothing is injected into unrelated conversations, and no state is smuggled into
hot memory (which is byte-budgeted and gets compacted). The ledger can be as long
as the work is.

## Install

Copy the skill into your host's skills directory:

```text
<skills-dir>/session-recall/SKILL.md
<skills-dir>/session-recall/references/ledger-format.md
```

Typical locations:

- **DSH** — `~/.dsh/skills/session-recall/`
- **Claude Code** — `~/.claude/skills/session-recall/`

Then, **in each workspace you want this in**, add the trigger to that workspace's
`AGENTS.md` (or `CLAUDE.md`) — see [`examples/AGENTS.md`](examples/AGENTS.md).
This step is what makes recall fire automatically; without it the skill only
loads when you name it explicitly.

> Keep the skill `description` ASCII. Hosts that validate skill frontmatter
> reject a non-ASCII description and drop the skill from the catalog silently —
> no error, it just never shows up.

## Use

Say any of:

- "继续上次的活" / "接着之前的活干"
- "我们做到哪了" / "还剩什么没干"
- "continue from last time" / "where were we"

The agent then:

1. finds this workspace's ledger and reports one candidate —
   `date | goal | status | open items`;
2. **asks you to confirm which prior session** before doing any work;
3. only after you confirm, reads the full entry and continues from its
   `Next step`.

When you stop for the day — or just say "先到这" — it appends a new entry to the
ledger. Stopping is not resuming; the skill treats them differently.

## The confirmation gate

The gate is the feature, not a formality. One workspace directory routinely holds
several unrelated projects, so a ledger naturally mixes threads, and the newest
entry is frequently *not* what you meant. So the skill forbids three specific
failure modes, all observed in real use:

- **Silently widening scope** — noticing other unrecorded work and folding it
  into the same question instead of asking "which ledger entry?" first.
- **Presenting a single candidate as the answer** — "it is the only entry" is not
  "it is the right entry".
- **Treating a reconstruction as fact** — when nothing was recorded, any rebuilt
  draft must label each line's source (*checked on disk* / *user said* /
  *inferred*) and be confirmed again before anything is touched.

## Ledger format

```md
## 2026-10-12 15:20 session-cee14a5f | Build session-recall skill
- status: paused            # paused | done
- Goal: give this workspace cross-session recall
- Key facts: <verified facts a successor must trust, with paths/commands>
- Decisions: <decision — why>
- Artifacts: <paths created/changed>
- Open items: <unfinished, one per line>
- Next step: <the single first action for the next session>
- Do not repeat: <dead ends and their reason>
```

Stored at `~/.dsh/session-recall/state/<slug>/ledger.md`, where `<slug>` is the
workspace absolute path with every non-`[a-z0-9-]` character escaped as `~` + its
uppercase hex code point (drive colon included: `:` → `~3A`). Full rules, slug
edge cases, archive trimming and anti-patterns:
[`references/ledger-format.md`](references/ledger-format.md).

## Design notes

- **One workspace = one directory = one ledger chain.** Never a global ledger —
  that leaks project context across projects.
- **Append-only.** Finished entries are never rewritten "to clean up".
- **Conclusions only.** Tool output and chat filler never go into a block.
- **Bounded.** At most five full blocks in `ledger.md`; older ones move verbatim
  to `archive/` behind a one-line pointer.
- **State on disk, not in hot memory.** Hot memory is injected into every turn of
  every workspace and is size-compacted; durable state there is both pollution
  and fragile.

## Limitations

- No automatic capture: entries are written when the user wraps up or asks. A
  session that ends abruptly records nothing (the fallback is a *confirmed*
  reconstruction, never a silent guess).
- No cross-machine sync — the ledger is a local file.
- The gate costs one question per resume. That is the intended trade: it is much
  cheaper than resuming the wrong work.

## License

MIT — see [LICENSE](LICENSE).
