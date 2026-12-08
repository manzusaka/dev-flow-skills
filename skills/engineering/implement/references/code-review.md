# 内部代码审查

`implement` 提交实现后读取本指引，执行一次 Standards / Spec 双轴并行审查。审查返回 findings 和结论；修复、提交和 Implementation Record 由 `implement` 负责。

## Process

### 1. Pin the fixed point

使用 `implement` 提供的 review fixed point。缺少 fixed point、无法通过 `git rev-parse <fixed-point>` 解析，或 diff 为空时停止并报告原因。

捕获 diff command：`git diff <fixed-point>...HEAD`（three-dot，比较起点为 merge-base），并用 `git log <fixed-point>..HEAD --oneline` 记录 commits 列表。

### 2. Read the requirements

使用 `implement` 提供的需求来源：设计产物流程读取 `requirement.md`；spec / 对话输入流程读取已确认的 spec 或需求及验收条件。来源缺失或无法读取时停止并请求补充，两个轴线都必须完成。

Spec 轴逐项核对 Scenarios，同时检查其他明确的业务规则和验收条件。以本次 diff 为审查范围，按需读取现有代码和测试；fixed point 之前已实现的功能可以作为需求已满足的证据，不因它未出现在 diff 中就报告缺失。

### 3. Identify the standards sources

Repo 中任何记录代码应该如何写的内容，例如 `CODING_STANDARDS.md` 或 `CONTRIBUTING.md`。

在 repo 自己记录的 standards 之外，Standards 轴线始终带有下面的 **smell baseline**：一组固定的 Fowler code smells（_Refactoring_ 第 3 章），即使 repo 没有任何约定也适用。有两条规则：

- **The repo overrides.** 已记录的 repo standard 永远优先；如果它认可 baseline 会标记的东西，就压制该 smell。
- **Always a judgement call.** 每个 smell 都是带 label 的 heuristic（例如 "possible Feature Envy"），不是硬性违规；和这里的其他 standard 一样，跳过 tooling 已经强制检查的内容。

每个 smell 按 _what it is_ -> _how to fix_ 读取，并对照 diff：

- **Mysterious Name** — function、variable 或 type 的名称没有说明它做什么或装什么。-> rename it；如果找不到诚实名称，设计本身可能浑浊。
- **Duplicated Code** — 同一 logic shape 出现在多个 hunk 或 file 中。-> 抽出共享形状，让两边调用。
- **Feature Envy** — method 访问另一个 object 的 data 多于自己的 data。-> 把 method 移到它羡慕的数据上。
- **Data Clumps** — 同几组 fields 或 params 总是一起出现。-> 包成一个 type 来传。
- **Primitive Obsession** — primitive 或 string 代替了值得拥有自有 type 的 domain concept。-> 给该 concept 一个小 type。
- **Repeated Switches** — 对同一 type 的相同 `switch`/`if` cascade 在改动中重复。-> 换成 polymorphism，或共享一个 map。
- **Shotgun Surgery** — 一个 logical change 迫使 diff 分散修改很多文件。-> 把一起变化的东西收拢进一个 module。
- **Divergent Change** — 一个 file 或 module 因多个无关原因被修改。-> 拆分，让每个 module 只因一个原因变化。
- **Speculative Generality** — 为 spec 没有的需求增加 abstraction、params 或 hooks。-> 删除它，inline 回来，直到有真实需要。
- **Message Chains** — caller 不该依赖的长链式导航 `a.b().c().d()`。-> 把这段导航藏到第一个 object 的一个 method 后面。
- **Middle Man** — class 或 function 基本只是在继续委托。-> 删掉它，直接调用真实目标。
- **Refused Bequest** — subclass 或 implementer 忽略或 override 了继承来的大部分内容。-> 去掉 inheritance，使用 composition。

### 4. Spawn both sub-agents in parallel

两个轴线分别由并行 sub-agents 直接审查，避免互相污染 context。

**Standards sub-agent prompt** — 包含：

- 完整 diff command 和 commit list。
- Step 3 中找到的 standards-source files 列表，以及 Step 3 的 smell baseline 全文。
- Brief：检查 diff 是否违反已记录的标准，引用标准文件和规则；检查 baseline smells，给出名称和对应代码。区分硬性违规与判断性建议，repo 标准优先，跳过 tooling 已强制检查的内容。按文件或 hunk 报告，控制在 400 words 以内。

**Spec sub-agent prompt** — 包含：

- 完整 diff command 和 commit list。
- Step 2 的需求文件或已确认的需求及验收条件全文。
- Brief：逐项核对 Scenarios 及其他明确要求，检查遗漏、部分实现、错误实现和未获要求的行为。以 diff 为审查范围，按需查阅已有代码和测试；已有实现满足需求时不误报缺失。每个 finding 引用对应需求和代码证据，控制在 400 words 以内。

向两个 prompts 都传入执行约束：按需运行针对性检查以验证具体问题，记录命令和结果；不重复运行完整测试套件。无法完成任一轴线时报告阻塞，不以自审代替或报告 pass。

### 5. Aggregate

在 `## Standards` 和 `## Spec` 下分别展示报告，不合并或跨轴重新排序 findings。每个轴线总结 findings 数量和最严重的问题（如有），并附上针对性检查的命令及结果。

向 `implement` 返回报告，由其记录审查结果、修复 findings；修复后由其运行完整测试套件并提交。审查只跑一轮。
