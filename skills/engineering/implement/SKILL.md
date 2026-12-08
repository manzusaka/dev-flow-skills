---
name: implement
description: 根据已确认的 requirement.md 与 plan.md、spec 或对话计划实现工作。适用于外部 loop 或用户要求按计划编写代码、以 TDD 迭代、记录实现过程并提交和审查时。
---

# Implement

实现调用上下文中已经决定的工作：设计产物流程读取 `requirement.md` 和 `plan.md`；也可直接使用 spec 或对话中的计划。所有输入都由调用上下文提供，包括 `<change-name>`。缺少所选流程的必要输入或 `<change-name>` 时停止并请求补充。上游敲定的内容就是输入：不重新打开计划。

只写入实现代码、适用的 `plan.md` 勾选与 `docs/spec/<change-name>/implementation.md`。不创建分支或做 checkpoint 提交；并行工作由调用方提供隔离的 worktrees。开始前确认当前 branch 是工作要落的地方。

## Process（设计产物输入）

1. 读取上下文中的 `requirement.md` 与 `plan.md`，复述实现范围和任务依赖。缺少文件或缺少足以确定测试边界的 Scenarios 时停止并请求补充。
2. 创建或更新 `docs/spec/<change-name>/implementation.md` 的 implement section，使用下方 Implementation Record 格式；按 `plan.md` 的任务依赖顺序执行。
3. 对代码行为变更，读取 [TDD 指引](references/tdd.md)，以 `requirement.md` 的 Scenarios 为主要锚点确定并复述测试边界；边界不清时询问用户。逐个观察 RED → GREEN，以最小行为增量实现。纯重构直接修改代码并运行现有测试；纯文档修改不强制先写测试。
4. 每轮增量完成时，向 Implementation Record 追加对应 Scenario 或任务、实现内容、测试命令和 RED/GREEN 结果；纯重构或纯文档修改记录实际验证方式和结果。相关任务完成且验证通过后，只勾选 `plan.md` 中实际完成的任务。
5. 全部任务完成后运行项目约定的完整自动化测试套件，失败则返回步骤 3–4 修复、记录并重新验证。通过后记录当前 `HEAD` 为 review fixed point（实现完成前不做提交，`HEAD` 全程不动），将代码、`plan.md` 勾选及已有 Implementation Record 一次提交到当前 branch，commit message 引用 `<change-name>`。
6. 读取并执行[内部代码审查指引](references/code-review.md)，提供 fixed point，并以 `requirement.md` 作为 Spec 轴来源。只有双轴并行审查完成后才继续；无法执行时停止并报告，不以自审代替或记录 `pass`。有 findings 就修复；行为缺陷修复同样按 TDD 观察 RED → GREEN，并在每轮修复后追加迭代记录。完整测试套件通过后再次提交修复，review 只跑一轮。
7. 更新 Implementation Record 的 fixed point、提交、审查、代码变更、测试情况及功能影响范围，报告完成。

## Implementation Record

记录在 `docs/spec/<change-name>/implementation.md`；目录或文件不存在则创建，已有 implement section 则更新。迭代记录持续追加，最终汇总按以下格式填写：

```markdown
# Implementation Record

## implement
- review fixed point: <提交前的 HEAD>
- commit: <最终实现提交 SHA>
- code-review: <pass | findings 已修复摘要>

### 迭代过程

- <任务或 Scenario>：<实现内容>；<测试命令及 RED/GREEN 结果，或实际验证方式和结果>

### 代码变更

| 模块 | 类型 | 文件 | 变更摘要 |
| --- | --- | --- | --- |
| <模块> | <新增 / 修改 / 删除> | <主要文件路径> | <变更内容> |

### 测试情况

| 测试文件 | 覆盖行为 | 变更 |
| --- | --- | --- |
| <测试文件> | <覆盖的行为> | <新增 / 修改> |

| 验证命令 | 结果 | 说明 |
| --- | --- | --- |
| <验证命令> | <通过 / 失败 / 未执行> | <结果或未执行原因> |

### 功能影响范围

#### 直接变更的功能
- <功能及变更>：<验证情况>

#### 可能受影响的关联功能
- <可能受影响的功能>：<验证情况，未验证时明确标注>
```

代码变更按模块分组，列出主要文件及新增、修改和删除；没有发生的类型省略。测试情况记录测试文件、覆盖行为、验证命令和最终结果；没有新增测试时说明原因。影响范围同时列出直接变更与可能受影响的关联功能及各自验证情况，没有内容时标注无。

## Process（spec / 对话输入）

1. 复述范围，使用调用上下文提供的 `<change-name>` 创建或更新相同路径和格式的 Implementation Record；记录当前 `HEAD` 为 fixed point。
2. 对代码行为变更，先读 [TDD 指引](references/tdd.md)，确定测试边界并逐个观察 RED → GREEN；边界不清时询问用户。纯重构直接修改代码并运行现有测试；纯文档修改不强制先写测试。每轮增量完成后按上述格式记录过程。
3. 运行项目约定的完整自动化测试套件；失败则返回步骤 2 修复、记录并重新验证。通过后将代码和已有 Implementation Record 提交到当前 branch。
4. 读取并执行[内部代码审查指引](references/code-review.md)，提供 fixed point，并以 spec 或对话中确认的需求及验收条件作为 Spec 轴来源；无法按双轴并行流程完成时停止并报告，不以自审代替。行为缺陷修复按 TDD 指引观察 RED → GREEN，每轮修复后追加迭代记录，完整测试套件通过后再次提交，review 只跑一轮。
5. 更新 Implementation Record 的最终汇总并报告完成。
