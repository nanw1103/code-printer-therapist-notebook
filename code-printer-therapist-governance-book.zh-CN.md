# 软件打印机治疗师：治理之书

*AI 时代的软件工程。[Nanw1103](https://github.com/nanw1103/software-printer-therapist-notebook)，Dec. 23, 2026*

![From Human Executor to Agent Governance](diagrams/from-human-executor-to-agent-governance.png)

## 转变

- 旧软件以人为执行中心：屏幕给人看，按钮给人点，表单给人填。活是人干的。
- 新软件以 agent 为执行中心：接口供调用，结果可解析，动作可验证。活是 agent 干的。
- 人上移一层，成为系统的 policy engine。

## 人的工作

- 目标：要什么结果。
- 边界：什么能碰，什么绝对不能碰。
- 权限：什么由 agent 自行决定，什么必须升级给人。
- 责任：结果仍然要有人负责。

## 软件的工作

- Agent 优先的接口：每项能力都可调用，结果结构化，错误清晰。
- 最小权限：任务需要什么，agent 就拿什么，不多给。
- 强制执行：policy 由系统检查，而不是靠模型记住。
- 安全网：dry-run、撤销、审计日志。

人编写 policy，软件强制执行。如果每个动作都要人来判断，人就仍然是执行者，只是按钮少了一些。

## 不该做什么

- 不做橡皮图章。什么都批准，不叫治理。
- 不把 prompt 当 policy。请求可以被无视，权限不能。
- 不让 agent 修改自己的 policy。
- 不在以人为中心的界面上贴个聊天机器人，就自称以 agent 为中心。

---

> **Agent 执行，人来治理，软件强制。**
