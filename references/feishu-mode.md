# Feishu Mode

Use Feishu mode when the async loop should run inside Feishu docs and comments.

## Default setup

Prefer two Feishu docs:

1. task doc
2. delivery plus review doc

If the user explicitly wants a single-doc mode, collapse both into one doc with separate sections.

## Source-of-truth rule

Treat the docs as the source of truth.
Treat chat as control plane only.

## Task doc guidance

Prefer one task per block.
Default fields:

- 任务名
- 状态
- 日期
- 目标
- 验收标准
- 红线
- 备注

Recommended status set:

- 待办
- 进行中
- 等待反馈
- 已完成
- 已暂停
- 已取消

## Delivery doc guidance

Keep each delivery block short and reviewable:

- 日期
- 我做了什么
- 我交付了什么
- 如需修改，请直接写哪里要改

Do not dump long process logs unless the user explicitly wants them.

## Feedback protocol

Interpret these comments as the main control language:

- 通过
- 修改：...
- 重做：...
- 继续推进
- 先停这里

When feedback is clear, act without further confirmation unless it crosses a red line.

## Best use cases

Feishu mode works best when:

- the user wants work to keep moving in docs instead of chat
- reviewers prefer comments and doc edits
- task assignment and delivery review should happen in one shared workspace
