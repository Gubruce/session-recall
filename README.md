# session-recall

**Cross-session memory for agent CLIs that have no session-start hook.**

给「没有 session-start 钩子」的 agent CLI 用的跨会话记忆技能。

---

## 中文说明

### 解决什么问题

Agent CLI 会失忆。关掉窗口再开一个新的，它就不知道你之前在干什么：定过什么决策、验证过什么、哪里还坏着、哪些路已经走死了。现成的方案（claude-mem 以及多数会话记忆技能）要么挂宿主的事件钩子，要么去解析宿主的会话记录文件。可如果宿主**两者都不给**，就没有东西可挂、也没有东西可索引。

### 怎么做的

两条通道，刻意分开：

- **磁盘上的账本文件**——完整状态：目标、已核实的事实、决策与理由、产物、未决项、下一步、别重犯的错误。**只在你要求续接时才读**。
- **工作区根目录的 `AGENTS.md`**——只放一句导航：「如果用户要求接着之前的活干，加载这个技能」。每轮自动注入，**只对本工作区生效**。

这样既不往无关对话里塞东西，也不把状态塞进热记忆（那有字节预算、会被自动压缩，既污染又脆弱）。账本在磁盘上，想多长就多长。

### 装法

把技能放进宿主技能目录：

```text
<skills-dir>/session-recall/SKILL.md
<skills-dir>/session-recall/references/ledger-format.md
```

常见位置：**DSH** 是 `~/.dsh/skills/session-recall/`，**Claude Code** 是 `~/.claude/skills/session-recall/`。

然后**在每个想启用它的工作区**里，把触发语写进该工作区根目录的 `AGENTS.md`（或 `CLAUDE.md`），照抄 [`examples/AGENTS.md.example`](examples/AGENTS.md.example)。这一步才让续接自动生效；不写的话，只有你明确点名这个技能它才会被加载。

> 技能的 `description` 必须保持 ASCII。会校验技能 frontmatter 的宿主遇到非 ASCII 描述会静默丢弃整个技能——没有报错，就是永远不出现。

### 怎么用

说这些话任一句就行：「继续上次的活」「接着之前的活干」「我们做到哪了」「还剩什么没干」，或英文的 "continue from last time" / "where were we"。

然后它会：① 找到本工作区的账本，报出一条候选（`日期 | 目标 | 状态 | 未决项`）；② **先问你是哪一次**，你确认之前什么都不动；③ 确认后才读完整条目，从「下一步」接着干。

要收工时（或只是说「先到这」）它会给账本追加一条新记录。收工和续接是两件事，它分得清。

### 那道确认闸门

闸门是功能本身，不是客套。一个工作区目录里常常并排放着好几个不相关的项目，账本自然会混着多条线，而**最新那条往往不是你要的**。所以技能明文禁止三种失败模式，都是真实踩过的：擅自扩大范围（发现别的没记录的活就并进同一个问题）、把唯一候选当成答案（「只有这一条」不等于「就是这一条」）、把重建当成事实（没记录时重建的草稿必须逐行标来源：磁盘查过 / 用户说的 / 推测，并且要再确认一次才能动）。

其余格式细节、slug 规则、归档裁剪与反模式见 [`references/ledger-format.md`](references/ledger-format.md) 与 [`examples/ledger.md`](examples/ledger.md)。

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
