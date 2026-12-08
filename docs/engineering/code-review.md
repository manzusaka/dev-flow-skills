# 内部代码审查

代码审查是 `implement` 的内部环节，执行指引位于 [code-review reference](../../skills/engineering/implement/references/code-review.md)。

`implement` 提交实现后提供 review fixed point，以及 `requirement.md`、spec 或对话中确认的需求和验收条件。审查按 Standards / Spec 两个轴线并行运行，分别报告结果。Spec 轴逐项核对 Scenarios 和其他明确要求，并按需查看已有代码和测试，避免把已有功能误报为缺失。

审查按需运行针对性检查，不重复运行完整测试套件。结果交回 `implement`，由其完成记录、修复、修复后的完整测试与提交；审查只执行一轮。
