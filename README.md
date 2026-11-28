# session-recall

给没有 session-start 钩子的 agent CLI 用的跨会话记忆。

Agent CLI 关掉窗口再开一个，就不知道你之前在干什么：定过什么决策、验证过什么、哪里还坏着、哪些路走不通。现成的会话记忆工具大多挂宿主事件，或者去解析宿主的会话记录。两个都不给，就没有东西可挂。

## 怎么做

两条通道，分开走：

- 磁盘上的账本。完整状态：目标、已核实的事实、决策与理由、产物、未决项、下一步、别重犯的错误。只在你要续接时读。
- 工作区根目录的 `AGENTS.md`。只放一句导航：如果用户要求接着之前的活干，加载这个技能。每轮自动注入，只对本工作区生效。

这样不往无关对话里塞东西，也不把状态放进热记忆。热记忆有字节预算，会被压缩，放久了又脏又容易丢。账本在磁盘上，想多长就多长。

## 装法

放进宿主的技能目录：

```text
<skills-dir>/session-recall/SKILL.md
<skills-dir>/session-recall/references/ledger-format.md
```

DSH 是 `~/.dsh/skills/session-recall/`，Claude Code 是 `~/.claude/skills/session-recall/`。

然后在每个想启用它的工作区里，把触发语写进 `AGENTS.md` 或 `CLAUDE.md`，照抄 `examples/AGENTS.md.example`。不写这一步，只有你点名它才会加载。

技能 description 必须保持 ASCII。有些宿主会校验 frontmatter，非 ASCII 描述会被静默丢掉，不报错，就是永远不出现。

## 怎么用

说「继续上次的活」「接着之前的活干」「我们做到哪了」「还剩什么没干」，或者英文的 “continue from last time”。

它会找到本工作区的账本，先报一条候选：日期、目标、状态、未决项。然后问你是哪一次。你确认之前它什么都不动。确认后才读完整条目，从「下一步」接着干。

收工或说「先到这」，它会给账本追加一条新记录。收工和续接是两件事，它分得清。

## 那道确认闸门

闸门是功能本身，不是客套。一个工作区目录里常并排放着几个不相关的项目，账本自然混着多条线，最新那条往往不是你要的。

所以技能明确禁止三种失败：发现别的没记录的活就并进同一个问题；把唯一候选当成答案，「只有这一条」不等于「就是这一条」；没记录时重建草稿却不标来源。

重建必须逐行标清楚：磁盘查过、用户说的、还是推测。标完还要再确认一次才能动手。

## 账本格式

```md
## 2026-10-12 15:20 session-cee14a5f | Build session-recall skill
- status: paused
- Goal: give this workspace cross-session recall
- Key facts: <successor must trust, with paths/commands>
- Decisions: <decision — why>
- Artifacts: <paths created/changed>
- Open items: <unfinished, one per line>
- Next step: <the single first action next session>
- Do not repeat: <dead ends and why>
```

存在 `~/.dsh/session-recall/state/<slug>/ledger.md`。slug 是工作区绝对路径，非 `[a-z0-9-]` 的字符转成 `~` 加大写十六进制码点，盘符冒号也算。细则见 `references/ledger-format.md`。

## 几条设计取舍

一个工作区一个目录一条账本链，不做全局账本，避免项目之间串味。账本只追加，写完的条目不回头改。只记结论，工具输出和聊天废话不进账本。最多保留五条完整记录，旧的整条移到 `archive/`，留一行指针。

## 局限

不会自动记录。要你说收工或续接才写。突然关掉的会话什么都不留，只能重建，而且要你确认。账本也不跨机器同步。每次续接都要问一句，这是故意的，比接错活便宜。

## 许可

MIT
