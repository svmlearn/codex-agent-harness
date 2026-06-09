# Codex Agent Harness

这是从一个实际产品项目里拆出来的 Codex 开发协作框架。它不是业务应用，而是一套给 AI coding agent 使用的项目级工作流约束。

它的重点是：让主 Agent、实现型 Sub-Agent、审查型 Sub-Agent、长任务 gate、反馈沉淀和流程进化之间有明确边界，避免开发过程只依赖聊天记录和临时记忆。

## 包含内容

```text
.codex/config.toml
  Stop hook 配置，用于接入 long-task-gate。

.codex/agents/
  项目级 Sub-Agent 定义，包括实现型 agent 和只读审查 agent。

.codex/skills/project-dev-workflow/
  Controller 工作流，用于判断是否需要 worktree、implementer、review、gate、handoff 和 progress。

.codex/skills/dev-builder/
  有边界的实现工作流。

.codex/skills/code-review/
  两阶段审查工作流：先看 spec compliance，再看 code quality。

.codex/skills/bug-fixer/
  面向已知 bug / 失败命令 / review finding 的证据优先修复流程。

.codex/skills/long-task-gate/
  长任务 completion gate，包括合同、硬校验、独立 verifier 和 Stop hook 行为。

.codex/skills/feedback-writer/
  记录可复用流程反馈，不记录普通项目事实。

.codex/skills/evolution-engine/
  从重复反馈中提出 AGENTS / skill / 模板改进建议。
```

## 不包含内容

这些不应该进入公开 harness 仓库：

```text
.codex/long-task/
.codex/feedback/
真实 gate report
真实 verifier output
私有项目 handoff / progress
项目密钥、服务器路径、账号、客户信息
高度绑定某个业务的私有 skill
```

## 如何移植到一个项目

1. 把 `.codex/` 复制到目标项目。
2. 修改 `.codex/skills/project-dev-workflow/SKILL.md`，让它指向目标项目自己的真相源文档。
3. 修改 `.codex/agents/implementer.toml` 和 `.codex/agents/code-reviewer.toml`，对齐目标项目的分支、worktree、提交、验证和合并规则。
4. 在目标项目 `.gitignore` 中忽略 `.codex/long-task/`、运行报告、缓存和真实反馈记录。
5. 只有在某个 domain skill 已经脱敏、泛化并且可复用时，才放进公开 harness；否则应留在目标项目私有仓库。

## 主要角色

### Controller

主 Agent 负责判断任务边界：

- 是否直接回答
- 是否需要 worktree
- 是否派发 implementer
- 是否派发 code-reviewer
- 是否启用 long-task-gate
- 是否需要 handoff / progress
- 是否允许 commit / push / merge

### Implementer

实现型 Sub-Agent 只执行明确任务书：

- 不依赖主会话隐含历史
- 不扩大需求
- 不乱碰未授权文件
- 不默认 push / merge
- 按任务书运行验证

### Code Reviewer

审查型 Sub-Agent 是只读角色：

- 先检查任务目标和文档约束是否满足
- 再检查 bug、回归、测试缺口和合并风险
- 有阻塞 spec 问题时先停在 Stage 1
- 不直接修代码

## Long Task Gate

`long-task-gate` 用来防止长任务在没有真正完成前，因为聊天回合结束而被口头宣布完成。

它把完成判断拆成两层：

1. 硬校验：命令、文件、证据等确定性检查。
2. 独立 verifier：另一个上下文根据 gate report 和证据判断是否真的完成。

主 Agent 可以 start / pause / resume / block，但不能直接写 complete。只有 `check.py` 在硬校验和 verifier 都通过后，才允许写入完成状态。

## 维护原则

- 保持 harness 通用。
- 不把某个产品的私有架构写死到通用 skill。
- 不提交真实任务记录、真实 verifier 输出或真实反馈。
- 不提交服务器、账号、客户、密钥和私有路径。
- 需要业务知识时，由目标项目自己的 `AGENTS.md`、PRD、架构文档和 handoff/progress 提供。

