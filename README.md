# async-collab-skill

## Way to AIC | 通往AI电商之路

Fixed README prefix for Way to AIC repositories.

- 官网 / Website: [waytoaic.com](https://waytoaic.com) | [www.waytoaic.com](https://www.waytoaic.com)
- 社群招募 / Community: `Way to AIC社群招募 | WaytoAIC.com`
- 公众号 / WeChat Official Account: `维正 WaytoAIC`
- 知识星球 / Xiaozhixing: `AI电商之路 WaytoAIC`
- AIC = `AI Commerce`

在 AI 重塑商业的时代，我们希望和每一个拥抱 AI 的卖家，找到场景，定义问题，积累能力，设计系统，共同通往 AI 电商之路。

Way to AIC 不是教学，不是工具，而是一条所有电商人共同走的进化之路。

后续 Way to AIC 相关 GitHub 项目，默认都应在 README 顶部保留这一前缀区块。

### WaytoAIC 理念 | Principles

| 中文 | English |
|---|---|
| 场景先于方法 | Context before method |
| AI 的价值来自真实业务场景，而不是技术本身。 | AI creates value through real business contexts, not through technology alone. |
| 问题先于答案 | Problem before answer |
| 定义问题，比拥有工具更重要。 | Defining the problem matters more than collecting tools. |
| 系统胜过技巧 | System over tricks |
| 技巧是术，系统才是道，决定卖家的上限。 | Tricks are tactical; systems define long-term leverage and ceiling. |
| 共创优于独行 | Co-creation over solo progress |
| 我们相信，真正的进化发生在共同探索的过程中。 | Real evolution happens through shared exploration. |

---

中文 | [English](#english)

## Quick Install

```bash
# Codex
curl -fsSL https://raw.githubusercontent.com/restart2000/async-collab-skill/main/install.sh | bash -s -- --target codex
```

```bash
# OpenClaw
curl -fsSL https://raw.githubusercontent.com/restart2000/async-collab-skill/main/install.sh | bash -s -- --target openclaw
```

```bash
# Version-pinned
curl -fsSL https://raw.githubusercontent.com/restart2000/async-collab-skill/v1.0.0/install.sh | bash -s -- --target codex --ref v1.0.0
```

安装后重启 Codex / OpenClaw。

---

一个把异步协作从“继续翻聊天记录”切换到“围绕任务源和交付面持续推进”的通用 skill。

它支持三种模式：

- `local`：本地文件或 Markdown 是唯一工作台
- `feishu`：飞书文档和评论是唯一工作台
- `hybrid`：任务与交付分布在本地和飞书两侧

## 中文

### 这个 skill 解决什么问题

很多 AI 协作一开始能跑，但几轮之后就会变成：

- 上下文都散落在聊天里
- 新任务和旧任务混在一起
- 交付物没有固定落点
- AI 不知道下一次应该从哪里继续

`async-collab-skill` 的目标就是把这件事变简单：

- 聊天只做控制面
- 任务源负责放任务
- 交付面负责放结果
- 反馈面负责写修改意见
- `memory/async-collab.md` 只做路由，不做项目数据库
- `HEARTBEAT.md` 定义最小续跑规则

### 适合谁

- 想让 AI 在聊天之外持续推进工作的人
- 想在本地文件、飞书文档或两者之间建立稳定协作面的人
- 想把“任务管理”和“交付审阅”从聊天中剥离出来的人

### 仓库结构

- [SKILL.md](./SKILL.md)
  主 skill 入口
- [references/local-mode.md](./references/local-mode.md)
  本地文件模式说明
- [references/feishu-mode.md](./references/feishu-mode.md)
  飞书模式说明
- [references/registry-format.md](./references/registry-format.md)
  注册表字段规范
- [memory/async-collab.md](./memory/async-collab.md)
  活跃协作项注册表
- [HEARTBEAT.md](./HEARTBEAT.md)
  最小心跳续跑规则

### 使用方式

1. 选模式：`local`、`feishu` 或 `hybrid`
2. 准备任务源和交付面
3. 在 `memory/async-collab.md` 里登记一条协作项
4. 让 AI 从任务源读取当前任务，而不是回头翻旧聊天
5. 在交付面或反馈面写 `通过 / 修改 / 重做 / 继续推进`

### 推荐提示词

直接在 Codex / OpenClaw 里说：

- `用 $async-collab 帮我搭一个本地 async collaboration loop`
- `用 $async-collab 把这个飞书协作整理成任务源 + 交付面`
- `继续按 memory/async-collab.md 里当前 active item 推进`

### 许可说明

- 当前仓库是公开可见、可学习和可使用的 `source-available` 仓库
- 默认不允许商用
- 如果你分发基于本仓库修改后的版本，需要保留源码与许可信息

---

## English

`async-collab-skill` is a reusable skill for running asynchronous AI collaboration from structured working surfaces instead of relying on old chat history.

It supports three operating modes:

- `local` for file- or markdown-based workflows
- `feishu` for doc- and comment-based workflows
- `hybrid` when tasks and deliveries live across both

### What it helps with

- keeping chat as control plane only
- separating task intake from delivery review
- giving AI a stable place to resume work from
- using a lightweight registry instead of a bloated project database
- defining a minimal heartbeat pickup rule for ongoing work

### Included files

- Main skill entry: [SKILL.md](./SKILL.md)
- Local mode guide: [references/local-mode.md](./references/local-mode.md)
- Feishu mode guide: [references/feishu-mode.md](./references/feishu-mode.md)
- Registry format: [references/registry-format.md](./references/registry-format.md)
- Routing registry: [memory/async-collab.md](./memory/async-collab.md)
- Heartbeat rule: [HEARTBEAT.md](./HEARTBEAT.md)

### Recommended use

Install the skill, choose an operating mode, define a task source and delivery target, then register the active loop in `memory/async-collab.md`.

From that point on, the agent should continue from the working surfaces rather than reconstructing state from past chats.

### License

This repository is public and source-available. Commercial use is restricted unless separately permitted by the repository owner.
