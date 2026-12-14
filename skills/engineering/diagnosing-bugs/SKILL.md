---
name: diagnosing-bugs
description: 定位棘手缺陷和性能回退的根因。适用于用户说 “diagnose” / “debug this”，或报告某些东西 broken、throwing、failing、异常变慢时；产出有证据的诊断，不承担修复或一般性能优化。
---

# Diagnosing Bugs

面向棘手 bugs 的纪律。只有在明确说明理由时才跳过阶段。

目标是证实根因、触发条件和代码位置，并提供可核查的因果证据。到诊断报告与临时实验清理为止；不输出修复方案、实施修复、建立正式回归测试或自动交接修复流程。

定位时可以添加临时日志、插桩、复现脚本和测试。开始前记录相关文件的原有状态，结束时只清理本次实验内容，保留用户既有改动。诊断报告与必要的脱敏证据可以保留。

探索 codebase 时，先读取 `CONTEXT.md`（如果存在），建立相关 modules 的清晰 mental model，并检查你将触碰区域的 ADRs。

## Redact

这个 skill 会要求你展示 commands、outputs 和捕获的 artifacts。**先 redact 掉每个 secret**——用 `<REDACTED>` 替换。Build loops 要针对 env vars 进行，让 credential 留在 environment 里而不是你展示的内容中。捕获的 artifacts 带有 auth headers：只引用携带 signal 的那些行。

如果 redact 后的 output 不足以诊断 bug，就说明情况并询问用户。

## Phase 1 - Build a feedback loop

优先建立针对该 bug 的 **tight** pass/fail signal，即它会在 _这个_ bug 上变红；bisection、hypothesis-testing 和 instrumentation 用它检验因果关系。无法复现时，走下文的已有证据路径。

优先投入精力让 loop 能准确捕获症状；当前环境无法复现时，转向已有证据路径。

### Ways to construct one - try them in roughly this order

1. **现有 failing test 或临时测试**，放在能触达 bug 的 seam 上：unit、integration、e2e 都可以。
2. **Curl / HTTP script**，打到运行中的 dev server。
3. **CLI invocation**，使用 fixture input，并把 stdout 与 known-good snapshot diff。
4. **Headless browser script**（Playwright / Puppeteer），驱动 UI，并断言 DOM/console/network。
5. **Replay a captured trace.** 把真实 network request / payload / event log 保存到磁盘，并在隔离环境中 replay 到代码路径。
6. **Throwaway harness.** 启动系统的最小子集（一个 service、mocked deps），用一次 function call 触发 bug code path。
7. **Property / fuzz loop.** 如果 bug 是 "sometimes wrong output"，运行 1000 个 random inputs 并寻找 failure mode。
8. **Bisection harness.** 如果 bug 出现在两个已知状态之间（commit、dataset、version），自动化 "boot at state X, check, repeat"，这样可以 `git bisect run`。
9. **Differential loop.** 用同一 input 跑 old-version vs new-version（或两个 configs），然后 diff outputs。
10. **HITL bash script.** 最后手段。如果必须由人点击，就用 `scripts/hitl-loop.template.sh` 驱动 _人_，让 loop 仍保持结构化。捕获的输出反馈给你。

构建正确的 feedback loop，后续假设就有了可重复检验的依据。

### Tighten the loop

把 loop 当作产品。只要有了 _一个_ loop，就继续 **tighten** 它：

- 我能让它更快吗？（Cache setup、跳过无关 init、缩小 test scope。）
- 我能让 signal 更尖锐吗？（断言具体 symptom，而不是 "didn't crash"。）
- 我能让它更 deterministic 吗？（Pin time、seed RNG、isolate filesystem、freeze network。）

一个 30 秒且 flaky 的 loop 几乎不比没有 loop 好；一个 2 秒 deterministic loop 才是 tight 的调试超能力。

### Non-deterministic bugs

目标不是 clean repro，而是 **higher reproduction rate**。循环触发 100x、parallelise、加 stress、缩小 timing windows、注入 sleeps。提高复现率，让实验结果可比较；无法获得可比较的结果时，转向已有证据路径并说明限制。

### When you genuinely cannot build a loop

明确说明无法复现，并列出已经尝试过什么。使用已有日志、trace、dump、HAR 或带 timestamps 的 screen recording，结合对应版本的代码验证假设。记录每份证据对应的环境、输入、时间与代码位置，区分直接观察和推断。

这条路径可以进入 Phase 3/4：每个 prediction 都要说明如何用现有证据核查，以及缺少什么观测。证据不足时，报告未证实的假设、缺口和下一步取证方式；需要用户提供材料或权限才能继续时，先执行 Phase 5 的清理与报告。

如果需要临时 production instrumentation，先获得相应许可。

### Completion criterion - a loop or an evidence path

有可运行的复现路径时，loop 应 **tight** 且 **red-capable**。你能指出 **一个 command**（script path、test invocation、curl），并且你已经至少运行过一次（展示 invocation 和 output，已 redact），且它满足：

- [ ] **Red-capable** - 它驱动真实 bug code path，并断言 **用户的 exact symptom**，能区分症状发生与未发生。不是 "runs without erroring"，而是必须能 _catch this specific bug_。
- [ ] **Deterministic** - 每次运行 verdict 相同（flaky bugs：按上文固定到高复现率）。
- [ ] **Fast** - 秒级，而不是分钟级。
- [ ] **Agent-runnable** - 你可以无人值守运行；human in the loop 只能通过 `scripts/hitl-loop.template.sh`。

无法构建 loop 时，完成条件改为：列出已尝试的复现方式、可用证据及其适用范围，再进入 Phase 3/4；跳过的复现与最小化步骤要明确记录。仅有可疑代码而无故障证据时，先报告取证缺口，不能宣称已定位。

## Phase 2 - Reproduce + minimise

运行 loop。看它变红，也就是 bug 出现。

确认：

- [ ] Loop 产出的 failure mode 是 **用户** 描述的那个，而不是附近另一个失败。
- [ ] Failure 能在多次运行中复现（或对于 non-deterministic bugs，复现率足够高，能用来调试）。
- [ ] 你已捕获 exact symptom（error message、wrong output、slow timing），后续阶段用它检验根因假设。

### Minimise

一旦变红，就把 repro 缩到 **仍会变红的最小场景**。逐个削减 inputs、callers、config、data 和 steps，每次削减后重新运行 loop；只保留 failure 的 load-bearing 部分。

原因：minimal repro 会缩小 Phase 3 的 hypothesis space（可怀疑的 moving parts 更少），让实验更容易区分候选根因。

完成条件：**每个剩余元素都是 load-bearing**，移除任意一个都会让 loop 变绿。

可复现路径在 reproduce 并 minimise 后继续；已有证据路径按 Phase 1 的替代完成条件进入 Phase 3。

## Phase 3 - Hypothesise

在测试任何假设前，生成 **3-5 个 ranked hypotheses**。单假设会锚定在第一个看似合理的想法上。

每个 hypothesis 必须 **falsifiable**：说明它会做出什么 prediction。

> Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

已有证据路径的 prediction 应指向可核查的观测，例如：“如果 X 是原因，故障 trace 中应先出现 Y，再进入 Z 代码分支；若出现 W，则排除 X。”

如果无法说明 prediction，这就是 vibe；丢弃或打磨它。

**测试前把 ranked list 展示给用户。** 用户常常有 domain knowledge，可以立即重排（"we just deployed a change to #3"），或知道哪些 hypotheses 已被排除。便宜 checkpoint，大幅省时。不要因此阻塞；如果用户 AFK，就按你的排序继续。

## Phase 4 - Instrument

每个 probe 或已有证据核查都必须映射到 Phase 3 的某个具体 prediction。实验时**一次只改变一个变量**；分析已有材料时，记录支持或反驳 prediction 的具体观测。

Tool preference：

1. **Debugger / REPL inspection**，如果环境支持。一个 breakpoint 胜过十条 logs。
2. **Targeted logs**，放在能区分 hypotheses 的 boundaries。
3. 永远不要 "log everything and grep"。

**给每条 debug log 加唯一 prefix**，例如 `[DEBUG-a4f2]`。最后 cleanup 就能一次 grep。未打 tag 的 logs 会存活；带 tag 的 logs 要删除。

**Perf branch。** 对 performance regressions，先明确异常变慢的场景与对照 baseline（timing harness、`performance.now()`、profiler、query plan）。有可比较的历史状态时使用 bisect；无法重跑时对照历史测量、profile 或 trace，并说明环境差异和测量限制。定位性能回退的原因，不扩展为一般性能优化。

Phase 4 完成条件：证据能串起触发条件、具体代码位置与用户症状，支持 root-cause hypothesis，且其他仍有竞争力的 hypotheses 已被排除。仅发现相关性或可疑位置还不算证实。否则回到 Phase 3/4 继续验证；无法继续取证时，以未证实状态进入 Phase 5。

## Phase 5 - Cleanup + diagnosis report

先记录复现步骤、实验输入、命令和必要的脱敏输出，再清理临时实验内容。无论已定位、未证实，还是因缺少材料而停止，都执行清理：

- [ ] 本次添加的 `[DEBUG-...]` 日志与其他临时插桩已移除。
- [ ] 本次创建的临时脚本、测试、harness 与实验配置已清理，临时修改已恢复。
- [ ] 对照开始时的状态检查差异，用户既有改动仍保留；如有无法恢复的实验残留，明确报告位置和原因。

然后输出紧凑的诊断报告：

```markdown
### Diagnosis

状态：已定位 / 未证实 / 因缺少材料而阻塞。

症状与触发条件：<用户报告的 exact symptom、相关输入、环境和版本>
根因与位置：<已证实的因果链及 file:line / function；未证实时明确说明>

| Hypothesis | Verdict | Key evidence |
| --- | --- | --- |
| <hypothesis> | Root cause / Rejected / Uncertain | <decisive evidence> |

### Evidence

- <复现步骤、关键实验命令与脱敏输出；无法复现时列出日志 / trace / dump 来源与代码对应关系>
- <证据限制、仍未排除的假设、缺口与下一步取证方式；没有则写 None>

### Cleanup

<已清理的临时实验内容，以及任何残留及原因>
```

只有因果证据满足 Phase 4 完成条件时，状态才是“已定位”。报告与清理结束后，本 skill 结束。
