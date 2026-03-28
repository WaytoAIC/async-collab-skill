# Async Collaboration Registry

Use this file as the smallest routing registry for active async collaboration loops.

Supported modes:

- `local`
- `feishu`
- `hybrid`

## How to use

Add one section per active project or task loop.
Keep it short. This file is only for routing and heartbeat pickup.

Default fields:

- `mode`
- `task-source`
- `delivery-target`
- `feedback-source`
- `goal`
- `next`
- `status`
- `red-lines`

## Active items

No active items yet.

When you start a real async collaboration loop, add a section here using the field set below.

<!--
Examples:

### 本地内容运营协作
- mode: local
- task-source: /absolute/path/to/tasks.md
- delivery-target: /absolute/path/to/delivery.md
- feedback-source: delivery.md 内联修改或 Decision 区块
- goal: 用本地 markdown 跑异步协作，不依赖外部文档平台
- next: 初始化任务区、交付区、反馈约定
- status: pending-input
- red-lines: 对外发布、花钱、不可逆操作需人工确认

### 客户项目协作
- mode: hybrid
- task-source: https://www.feishu.cn/wiki/...
- delivery-target: /absolute/path/to/reports/client-a.md
- feedback-source: 飞书评论 + 本地交付稿修订
- goal: 任务在飞书流转，正式交付物落本地仓库
- next: 明确哪一侧是任务真源、哪一侧是正式输出
- status: active
- red-lines: 外发、花钱、权限变更需人工确认
-->
