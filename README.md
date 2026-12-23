# distill-memory

一个给 coding agent 用的 skill：把某个项目里攒下的经验，提炼成所有项目都能用的全局规则。写之前先给你看清单，你同意哪几条就写哪几条。

> An agent skill that distills lessons from the current project's memory and rule files into your agent's global rules. It shows you a list first and writes only the items you approve. The instructions are in Chinese.

## 为什么要它

Claude Code 会自动记笔记，但每个项目各记各的。你在 A 项目里纠正过它"先讨论再动手"，换到 B 项目还得再说一遍。这个 skill 把这类经验挑出来，写进全局规则，以后每个项目都会读到。

## 安装

skill 不需要安装程序，把文件夹放到 agent 会读的位置就行。

Claude Code：

```bash
git clone https://github.com/neystan/distill-memory.git ~/.claude/skills/distill-memory
```

Codex、Gemini CLI、Antigravity、Copilot CLI、Cursor、OpenCode、pi：

```bash
git clone https://github.com/neystan/distill-memory.git ~/.agents/skills/distill-memory
```

更新时在那个文件夹里运行 `git pull`，卸载就删掉文件夹。

## 使用

在项目里打开 agent，点名运行：

| agent | 输入 |
|---|---|
| Claude Code | `/distill-memory` |
| Codex | `$distill-memory` |
| 其他 | 直接说"用 distill-memory 这个 skill" |

它会先认清自己是哪个 agent，读当前项目的记忆和规范文档，然后列出清单，停下来等你。清单大致是这样（内容是虚构的）：

> 1. 动手前先用几句话说明做法，得到同意再改。（来自笔记 discuss-first）
> 2. 提交前看一眼暂存区，别带上无关的改动。（来自 AGENTS.md）
>
> 拿不准：接口统一用复数命名。看不出是你的习惯还是团队的规定。

你回"第 1 条可以"，它就只写第 1 条。

默认只管当前的 agent 和当前项目。想扩大范围就直接说，比如"所有项目都看"或"把 Codex 的也算上"。

## 它不会做的事

- 你同意之前，不写任何文件。
- 不改原来的项目记忆和规范文档。
- 不把密钥、服务器地址、账号和一次性的授权放进全局规则。

这些是写给模型看的要求，不是程序上的限制，写入前请看一眼清单。

## 支持的 agent

读哪里、写哪里，都写在 [SKILL.md](SKILL.md) 的表格里。各家目前的情况：

| agent | 情况 |
|---|---|
| Claude Code、Codex | 在 Windows 上试过，能认出这个 skill |
| Gemini CLI、Antigravity、Copilot CLI、OpenCode、pi | 位置按官方文档或源码整理，没有实际跑过 |
| Cursor | 同上；全局规则只能在设置里填，需要你自己粘贴 |

大多数 agent 只有你点名才会运行它。Antigravity 的文档没写支持这个限制，可能会自己运行，但同样会先列清单等你。

发现位置不对或者变了，欢迎提 issue。

## 文件

- `SKILL.md`：skill 的全部内容。
- `agents/openai.yaml`：只有 Codex 会读，作用是不让它自己运行这个 skill。

## 许可证

[MIT](LICENSE)
