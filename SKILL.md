---
name: distill-memory
description: 从当前项目的记忆和规范文档里挑出换个项目也成立的经验，用户同意后写进当前 agent 的全局规则。只在用户点名时用。
argument-hint: "[别的项目或 agent，不写就是当前的]"
disable-model-invocation: true
---

# 提炼全局经验

1. 先认清自己是哪个 agent，在下面的表里找到对应的一行。
2. 读当前项目的记忆和规范文档。
3. 挑出换个项目也成立的经验，合并成一张清单给用户看，然后停下来等。
4. 用户同意哪几条，就把哪几条写进这个 agent 的全局规则。

默认只管当前这个 agent 和当前项目。用户点名了别的项目或别的 agent，才把它们加进来。

- 用户同意之前不写任何文件；项目记忆和规范文档始终不动。
- 规范文档里多半是这个项目自己的规定，只挑用户的做事习惯和通用原则；看不出是用户的还是团队的，算拿不准。
- 每条一两行，注明来自哪条笔记或哪份文档。和现有全局规则重复或冲突的、拿不准的，单独列出来。
- 密钥、服务器地址、账号和一次性的授权不收。
- 全局规则尽量不超过 20 条，超过时先问用户删哪几条。

| agent | 读：项目记忆 | 读：项目规范文档（在项目文件夹里） | 写：全局规则 |
|---|---|---|---|
| Claude Code | `~/.claude/projects/<项目>/memory/` | `CLAUDE.md`、`CLAUDE.local.md`、`.claude/rules/` | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/memories/`、`~/.codex/memories_v2/`，不分项目，只取和当前项目有关的 | `AGENTS.md` | `~/.codex/AGENTS.md` |
| Gemini CLI、Antigravity | `~/.gemini/tmp/<项目>/memory/`，只有 CLI 有 | `GEMINI.md`、`AGENTS.md`、`.agents/rules/` | `~/.gemini/GEMINI.md` |
| Copilot CLI | 在云端，读不到 | `.github/copilot-instructions.md`、`.github/instructions/`、`AGENTS.md` | `~/.copilot/copilot-instructions.md` |
| OpenCode | 没有 | `AGENTS.md`，没有就看 `CLAUDE.md` | `~/.config/opencode/AGENTS.md` |
| pi | 没有 | `AGENTS.md` 或 `CLAUDE.md` | `~/.pi/agent/AGENTS.md` |
| Cursor | 没有 | `.cursor/rules/`、`AGENTS.md` | 只能在设置里填，把文字给用户自己粘 |

表里没有的 agent，或者位置对不上时，查它的官方文档。
