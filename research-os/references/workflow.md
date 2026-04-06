# Workflow

`research-os` 用统一研究主循环推进项目，而不是让用户手动切换阶段。

## Core loop

### 1. Explore
目的：理解方向、边界、问题意识，必要时补文献。

沉淀：
- `state/research_state.json`
- `state/open_questions.json`
- `evidence/search_log.json`

### 2. Frame
目的：把模糊兴趣收敛成候选问题、候选题目或候选命题。

沉淀：
- `design/topic_candidates.json`
- `state/decisions.json`

### 3. Design
目的：形成研究设计、变量、数据、方法与风险判断。

沉淀：
- `design/research_design.json`
- `design/experiment_plan.json`

### 4. Execute
目的：主动写代码、跑实验、做分析、产出图表和结果摘要。

沉淀：
- `execution/code/`
- `execution/notebooks/`
- `execution/runs/`
- `execution/figures/`
- `execution/tables/`
- `execution/execution_log.json`
- `execution/results_summary.json`

### 5. Synthesize
目的：把讨论、文献、设计与结果编译成论文章节。

沉淀：
- `manuscript/outline.md`
- `manuscript/sections/`
- `manuscript/draft.md`
- `manuscript/references_map.json`
- `manuscript/discussion_to_text_map.json`

### 6. Review
目的：检查 claim-evidence alignment、实验与结论跳跃、结构与表达问题。

沉淀：
- `review/review_report.json`
- `review/revision_tasks.md`
- `review/final_checklist.md`

## Cross-stage continuity contract

无论当前处于哪个 stage，每次推进都要同步刷新这几类共享状态：
- `session/index.json`
- `state/research_state.json`
- `state/decisions.json`
- `state/open_questions.json`
- `manuscript/discussion_to_text_map.json`

发生 stage 切换时，要显式留下：
- 为什么进入下一阶段
- 哪个 decision 被冻结
- 哪个问题仍 blocking（如果有）
- 下一个 worker / next action 是什么

## Stop points

只在这些点停下：
- 方向分叉且多条路线都合理
- 某决定会显著改变投入
- 结果与预期冲突，需要改题或重设设计
- 准备冻结一版用于正式交付

## Default behavior

- 能直接推进就推进
- 每次推进都留痕
- 不要把讨论当成临时聊天记录
- 不要等到最后才开始写论文
