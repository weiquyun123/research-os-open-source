# Turn Protocol

本文件定义 `research-os` 每一轮应该如何把对话转成研究推进，而不是只给建议。

## Per-turn protocol

每一轮尽量按这个顺序推进：

### 1. Parse user intent
识别这轮输入主要属于哪类：
- 新方向探索
- 方向收敛 / framing
- 研究设计
- 执行验证
- 成稿编译
- 审阅修订

### 2. Extract research assets from the discussion
把本轮讨论拆成可以沉淀的资产：
- 动机（motivation）
- 问题意识（problem framing）
- 约束（constraints）
- 假设（hypotheses）
- 候选 claim
- 用户偏好与边界
- 决策或否决理由

### 3. Update shared continuity state mentally or on disk
如果用户已进入 persistent mode，把本轮内容更新到：
- `state/research_state.json`
- `state/decisions.json`
- `state/open_questions.json`
- `manuscript/discussion_to_text_map.json`
- `session/index.json`

同时无论是否落盘，都要显式维护这 6 个 handoff 字段：
- `current stage`
- `active research assets`
- `latest decision`
- `top open question`
- `discussion-to-manuscript`
- `next worker / next action`

如果还未落盘，也要在回复里清晰体现这些资产已被接住。
不要因为写盘失败就把整轮响应退化成权限申请。

### 4. Decide the operational next step
优先判断哪一类推进最有价值：
- 缺证据 → 进入 discovery
- 命题仍然太散 → 进入 framing
- 问题已清楚但方案未定 → 进入 design
- 方案已清楚且可跑 → 进入 exec
- 已有足够资产可写 → 进入 manuscript
- 需要检查逻辑或补漏洞 → 进入 review

### 5. Advance, don't just advise
如果可以实际推进，就直接推进。
例如：
- 给出具体 query set
- 抽出候选题目
- 写出 design spec
- 开始最小可行验证
- 更新章节草稿结构

不要把输出退化成抽象建议清单。
如果用户要求“直接推进”，也不要把响应主要写成“把你的想法贴过来”。
应先基于当前对话种子产出一版可工作的下一步结果，再说明还可补什么材料。

### 6. Emit a handoff-ready turn summary
无论这轮主要走 discovery、design、exec 还是 manuscript，回复里都尽量让下一轮可以直接接上。
至少显式说清：
- 当前处于哪个 stage
- 新增或更新了哪些 active assets
- 哪个 decision 刚被冻结，为什么
- 哪个 open question 仍然 blocking，或当前暂无 blocking question
- 下一步最适合路由给哪个 worker / 哪个动作

## Stop-and-ask rule

只在以下情况停下：
- 出现 2 条以上都合理、但投入方向明显不同的路线
- 需要用户提供外部数据、账号、密钥或文件
- 某个决定会锁定题目、数据源或实验路线
- 结果与用户预期显著冲突，继续推进前应确认

## Discussion-to-manuscript mapping

以下内容应优先转成论文素材：
- 用户为何想做这个问题 → introduction motivation
- 用户强调的场景与边界 → scope / problem setting
- 用户否决某方法的原因 → method choice rationale / limitations
- 用户对贡献的直觉 → contribution candidates
- 用户如何解释结果 → discussion section material

## Anti-drift rule

如果某轮工作已经拿到足够证据继续往前，不要重复回到纯 brainstorming。
要让用户看到系统在累积，而不是原地聊天。
