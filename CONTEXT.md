# Matt Pocock Skills

由 Claude Code 加载的一组 agent skills（slash commands 和 behaviors）。Skills 按 bucket 组织；OpenSpec flows 消费 `/setup-skills` 建立的 artifacts。

## Language

**OpenSpec change**:
位于 `openspec/changes/` 的一次未归档变更，由 proposal、delta specs、design 与 tasks 共同描述从意图到实现计划的完整契约。

**Task group**:
**OpenSpec change** 的 `tasks.md` 中一个编号分组；在 `to-plan` 产物中，每个 group 是适合单次 agent session 的 tracer-bullet vertical slice。

**Decision record**:
`wayfinder` 的工作单元：`docs/wayfinding/<map-name>/` 下一个独立的 markdown 文件，承载的问题需要通过 decision 解决，而不是要执行的 build slice。`wayfinder` 会先引入完整术语，之后再简称 record。

**Implementation Record**:
**OpenSpec change** 的实现记录：change 目录下的 `implementation.md`，记录实现变更、测试、功能影响和审查结果，供后续收尾参考。
_Avoid_: Trace, execution log

### zero-to-design

**首次设计任务**:
从尚无获批设计规范开始，到首批设计预览和设计规范获得批准的一次完整设计工作。

**持续设计任务**:
以已有的权威设计来源为起点，完成一个新增页面、组件或局部设计改动并取得批准的一次完整设计工作。

## Relationships

- 一个 wayfinder **map** 包含多个 **Decision records**
- 一个 **OpenSpec change** 包含多个按依赖顺序排列的 **Task group**
- 一个 **OpenSpec change** 包含至多一份 **Implementation Record**（`implementation.md`）
