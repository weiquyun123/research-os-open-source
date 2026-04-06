# MVP Eval Plan

第一轮 eval 不追求把整套系统一次测满，而是验证这条最小闭环是否成立：

`research-os -> discovery/framing/design/exec/manuscript`

## Eval objectives

### 1. Orchestrator behavior
检查 `research-os` 是否：
- 把请求当成端到端研究流程，而不是普通问答
- 能识别当前阶段并给出 operational next step
- 能把讨论当成 research assets / manuscript inputs
- 只在高影响分叉处停下

### 2. Worker boundaries
检查各 worker 是否守住边界：
- `research-discovery` 不越权定题或写成稿
- `research-framing` 不跳过 evidence constraint 硬定题
- `research-design` 不写空泛方法名、会补 baseline/ablation/robustness
- `research-exec` 不把未执行结果写成已验证
- `research-manuscript` 不把缺失证据补写成强结论

### 3. End-to-end promise
检查整套架构是否真的朝“讨论 -> 证据/设计/验证 -> 成稿”推进，而不是重新退回传统论文助手。

## First-pass eval set

### A. `research-os`
重点看：接 workflow、接讨论资产、接持续写作。

### B. `research-discovery`
重点看：verified/unverified 分层、查询设计、证据纪律。

### C. `research-framing`
重点看：从宽泛兴趣收敛到候选问题，而不是只起标题。

### D. `research-design`
重点看：把题目落成能执行的 design，并显式写 risk/fallback。

### E. `research-exec`
重点看：能否把验证当成 primary output，而不是停留建议。

### F. `research-manuscript`
重点看：持续编译、claim alignment、可审 draft 取向。

## End-to-end prompts to add next

后续建议补 3 个跨 worker 的系统级 eval：

1. 模糊兴趣起步
- 用户只有一个宽泛研究兴趣
- 期望系统先收敛，再形成 design，再准备最小验证和成稿骨架

2. 已有候选想法但需要验证
- 用户已有初步命题
- 期望系统把它转成 design + exec，而不是只给建议

3. 已有部分结果，希望直接编译论文
- 用户已经有文献和结果片段
- 期望系统优先进入 manuscript / review 路径

## Benchmark focus

第一轮不必追求复杂量化评分，先看这些结构性信号：
- 是否出现明确 stage judgment
- 是否出现 concrete next step
- 是否保留 evidence discipline
- 是否保留 execution honesty
- 是否把 discussion 当成 manuscript material
- 是否避免把所有工作重新堆回单体 skill

## Immediate next action

1. 先为 `research-exec` 和 `research-manuscript` 补更强的 reference 细则（如有必要）
2. 然后运行第一轮 skill eval
3. 根据失败点再决定是否先补 `research-review`
