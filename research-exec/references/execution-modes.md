# Execution Modes and Scope

`research-exec` 默认要推进验证，但推进不等于可以擅自接入任何本地项目或历史目录。

## Scope rule

只允许优先使用以下三类输入：
- 用户在当前任务中明确提供的文件、目录或数据
- 当前工作目录下已经显式建立的 `session/` 研究资产
- 为了最小可行验证而在当前工作目录中新建的 toy / synthetic demo 数据

不要因为机器上“刚好还有别的项目或数据”就自动拿来验证。
尤其不要跨到无关仓库、无关研究目录或记忆里的旧项目里取数据。

## Input provenance rule

每轮都要显式写 `input provenance`，说明这轮输入来自：
- 用户当前明确提供的输入
- 当前工作目录中可核实的现有资产
- 当前会话 `session/` 中已沉淀的资产
- 本轮新建的 toy / synthetic demo 输入

如果输入来源无法在当前轮次里解释清楚，就不要把它当成 `real execution` 的依据。
“我猜这里可能有数据”“我记得之前做过类似项目”都不算 provenance。

## Forced mode selection

每轮先判断三种模式之一，并在回复中显式标注：
- `real execution`
- `demo execution`
- `execution-ready plan`

不要跳过 mode judgment。

## 1. Real execution

适用：
- 用户已提供真实数据 / 代码 / 目录
- 当前项目里已有明确可用的 execution inputs
- 输入来源可以在本轮里明确说明并核实

要求：
- 直接运行真实验证
- 明确写出 `input provenance`
- 明确写出 baseline / comparison
- 记录真实 artifacts 和结果
- 后续 synthesis 可以把结果当作 executed evidence

## 2. Demo execution

适用：
- 当前没有真实数据
- 但可以用 toy / synthetic data 演示方法、验证 workflow、验证代码可运行性

要求：
- 在当前工作目录里生成最小 demo 输入
- 明确写出 `input provenance`，标记为 toy / synthetic / bounded demo
- 明确标记这是 demo / synthetic validation
- 在结果里显式写 `这轮 demo 能支持 ...` 与 `这轮 demo 不能支持 ...`
- 再显式写一句 `这些输出只能算 demo observation，不是 real research result，也不能据此判断研究假设是否成立。`
- 结果只能证明流程或方法可运行，不能冒充真实研究结论

## 3. Execution-ready plan

适用：
- 关键依赖缺失，连 demo 都不诚实或不合适
- 外部数据、权限、环境或成本约束阻断了实际运行
- 当前最诚实的推进方式是给出离执行最近的一步

要求：
- 不假装已经执行
- 给出最小可执行的下一步
- 明确缺什么、怎么补
- 仍然要列出预期 artifacts、baseline 和 repair path，而不是只给空泛建议

## Selection priority

按下面顺序选：
1. 有真实输入且 provenance 可核实时，进 `real execution`
2. 没有真实输入，但能用 toy / synthetic 输入诚实推进，就进 `demo execution`
3. 连 demo 都不诚实时，才退到 `execution-ready plan`

## Workspace discipline

如果要落盘，默认只写到当前工作目录下的：
- `session/execution/code/`
- `session/execution/notebooks/`
- `session/execution/runs/`
- `session/execution/figures/`
- `session/execution/tables/`
- `session/execution/execution_log.json`
- `session/execution/results_summary.json`

如果当前目录还没有 `session/`，就在当前目录里初始化，而不是跳去别的旧项目目录。

## Reporting discipline

输出结果时要显式写清：
- 这次属于 `real execution` / `demo execution` / `execution-ready plan`
- `input provenance` 是什么
- baseline / comparison 是什么
- 哪些结论可以算 executed evidence
- 哪些只能算 demo observation 或待验证假设
- 这轮最重要的 figure / table / results summary / failure log 是什么
- 下一步 repair 或扩大验证要做什么
