# Implement

`implement` 根据已经确认的需求和计划编写代码、验证并提交，再执行内部双轴审查。它是 model-invoked skill，用户或外部 AI 流程都可以调用。

设计产物流程由调用上下文提供 `requirement.md`、`plan.md` 和 `<change-name>`。Skill 读取 requirement 中的 Scenarios 确定测试边界，按 plan 的依赖顺序逐项实现，验证通过后勾选已完成的任务。缺少必要输入或无法确定测试边界时停止并请求补充。它也支持将 spec 或对话中已确认的计划作为输入；这两种输入同样需要提供 change name。

代码行为变更遵循[内置 TDD 指引](../../skills/engineering/implement/references/tdd.md)：每次先观察针对目标行为的测试 RED，再实现并观察 GREEN。纯重构直接修改代码并运行现有测试；纯文档修改不强制先写测试。

整个迭代期间，`implement` 在 `docs/spec/<change-name>/implementation.md` 中增量记录任务或 Scenario、实现、测试命令和结果。记录沿用 Implementation Record 格式，最终汇总代码变更、测试情况、功能影响和审查结果。

所有任务完成并通过完整测试套件后，skill 记录当前 `HEAD` 为 review fixed point，提交实现及已有记录，然后以 fixed point 和提供的需求为依据执行一次双轴 code review。审查发现问题时修复、重新运行完整测试并提交修复；最终更新记录。提交后的记录更新留在工作区。

Skill 提交到当前 branch，不创建分支或 checkpoint 提交。并行实现的工作区隔离与中断恢复由调用方负责。
