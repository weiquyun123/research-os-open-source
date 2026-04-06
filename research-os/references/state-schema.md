# State Schema

本文件定义 `research-os` 第一版共享项目状态结构。

## Root layout

```text
session/
  index.json
  diary.md

  state/
    research_state.json
    decisions.json
    open_questions.json
    user_preferences.json

  evidence/
    papers/
    search_log.json
    claims.json
    support_map.json
    gaps.json
    clusters.json

  design/
    topic_candidates.json
    selected_topic.json
    research_design.json
    experiment_plan.json

  execution/
    code/
    notebooks/
    runs/
    figures/
    tables/
    execution_log.json
    results_summary.json

  manuscript/
    outline.md
    sections/
    draft.md
    references_map.json
    discussion_to_text_map.json

  review/
    review_report.json
    revision_tasks.md
    final_checklist.md
```

## `session/index.json`

```json
{
  "project": "example-project",
  "created": "2026-04-01T10:00:00Z",
  "last_updated": "2026-04-01T10:00:00Z",
  "current_stage": "explore",
  "stages_completed": [],
  "output_language": "zh-CN",
  "active_assets": [
    "state/research_state.json",
    "evidence/search_log.json"
  ],
  "next_handoff": {
    "worker": "research-discovery",
    "action": "build initial verified evidence bundle",
    "why": "当前缺可信文献基础"
  }
}
```

## `state/research_state.json`

```json
{
  "project_goal": "用户想解决的研究问题或交付目标",
  "current_stage": "explore",
  "active_hypotheses": [],
  "current_focus": "当前正在推进的子问题",
  "known_constraints": [],
  "active_assets": [
    "evidence/papers/",
    "design/research_design.json"
  ],
  "latest_decision": {
    "summary": "先做文献基础，再进入最小验证",
    "decision_ref": "state/decisions.json#d-001"
  },
  "top_open_question": {
    "summary": "主要关注因果识别还是预测性能？",
    "question_ref": "state/open_questions.json#q-001"
  },
  "discussion_to_manuscript": [
    {
      "note": "用户强调真实失败过程也要进论文",
      "target_section": "discussion/limitations"
    }
  ],
  "next_worker": "research-discovery",
  "next_action": "先补 verified literature，再冻结设计边界",
  "last_updated": "2026-04-01T10:00:00Z"
}
```

## `state/decisions.json`

```json
[
  {
    "decision_id": "d-001",
    "date": "2026-04-01",
    "stage": "frame",
    "decision": "先做文献基础，再进入最小验证",
    "why": "当前命题边界仍然太宽",
    "impact": "延后正式写作，先补 evidence",
    "frozen_by": "research-os",
    "affects": ["evidence", "design"],
    "status": "active"
  }
]
```

## `state/open_questions.json`

```json
{
  "questions": [
    {
      "question_id": "q-001",
      "question": "主要关注因果识别还是预测性能？",
      "status": "open",
      "blocking": true,
      "stage": "frame",
      "owner": "research-os",
      "unblocks": ["design/research_design.json"],
      "suggested_next_worker": "research-framing"
    }
  ]
}
```

## `evidence/support_map.json`

```json
{
  "claims": [
    {
      "claim": "某机制在特定情境下成立",
      "support": ["paper-slug-a", "paper-slug-b"],
      "confidence": "medium",
      "notes": "只基于 verified papers"
    }
  ]
}
```

## `execution/results_summary.json`

```json
{
  "runs": [
    {
      "run_id": "run-001",
      "objective": "最小可行验证",
      "result": "支持部分假设",
      "artifacts": ["figures/plot1.png", "tables/table1.csv"]
    }
  ]
}
```

## `manuscript/discussion_to_text_map.json`

```json
{
  "items": [
    {
      "source": "用户讨论中的动机说明",
      "source_type": "discussion",
      "source_turn_ref": "turn-2026-04-01-001",
      "destination": "introduction/motivation",
      "status": "drafted",
      "claim_scope": "supported-by-discussion",
      "notes": "后续若有 literature support，可同步补到 references_map.json"
    }
  ]
}
```

## Ownership rule

共享 continuity state 以 `research-os` orchestrator 为 canonical owner：
- `session/index.json`
- `state/research_state.json`
- `state/decisions.json`
- `state/open_questions.json`

各 worker 负责产出本域资产，并回传应该写入哪些 shared-state delta：
- `research-discovery` → evidence assets + support/gap deltas
- `research-design` → design assets + decision/open-question deltas
- `research-exec` → execution assets + result/failure deltas
- `research-manuscript` → manuscript assets + discussion/claim deltas

如果当前轮次不写盘，也要在回复里按同构字段显式给出这些 delta，保证下一轮 handoff 不丢失。

## Principle

研究过程中的每个核心 claim，最好都能回指到：
- `evidence/` 中的文献证据，或
- `execution/` 中的验证结果。
