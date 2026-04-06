# Compilation Rules

`research-manuscript` 负责把全过程资产编译成论文，而不是从零凭空生成一篇看似完整的文本。

统一写入目录为 `session/manuscript/`。
如果当前环境不适合写盘，仍应在回复里按同构结构输出，而不是退回纯写作建议。

## Sources to compile from

优先使用四类来源：
- 用户讨论中的动机、边界、判断
- `evidence/` 中 verified literature
- `design/` 中研究设计与实验计划
- `execution/` 中真实结果、图表、表格与日志

如果存在更结构化的 bridge 资产，也优先复用：
- `session/evidence/citation_memory.json`
- `session/evidence/support_map.json`
- `session/execution/runs/*/failure_log.json` / `run_record.json`

## Manuscript asset layout

最小 persistent outputs：
- `session/manuscript/outline.md`
- `session/manuscript/sections/`
- `session/manuscript/draft.md`
- `session/manuscript/references_map.json`
- `session/manuscript/discussion_to_text_map.json`
- `session/manuscript/claim_status.json`

## `session/manuscript/references_map.json`

```json
{
  "sections": {
    "related_work": [
      {
        "text_span": "Recent work has focused on structured extraction from financial disclosures.",
        "source_type": "verified_literature",
        "source_refs": [
          "session/evidence/papers/llm-financial-extraction-2024.json"
        ]
      }
    ],
    "results": [
      {
        "text_span": "On the initial 30-report benchmark, the extraction pipeline achieved stable field-level coverage but still showed numeric copy errors.",
        "source_type": "executed_evidence",
        "source_refs": [
          "session/execution/results_summary.json",
          "session/execution/tables/run-2026-04-02-001_metrics.csv"
        ]
      }
    ]
  }
}
```

## `session/manuscript/discussion_to_text_map.json`

```json
{
  "mappings": [
    {
      "discussion_note": "The project is motivated by whether LLMs can reliably extract financial-report facts into structured investment cards.",
      "manuscript_target": "introduction",
      "text_status": "drafted",
      "text_span": "This study investigates whether LLM systems can reliably convert financial-report disclosures into structured investment cards suitable for downstream research workflows."
    }
  ]
}
```

## `session/manuscript/claim_status.json`

```json
{
  "claims": [
    {
      "claim_id": "c1",
      "claim_text": "LLM-based extraction can produce usable first-pass structured cards from financial reports.",
      "status": "supported",
      "support_refs": [
        "session/execution/results_summary.json"
      ],
      "notes": "Supported for first-pass usability, not yet for error-free extraction."
    },
    {
      "claim_id": "c2",
      "claim_text": "The method is robust enough for production deployment without human review.",
      "status": "pending-execution",
      "support_refs": [],
      "notes": "Current execution evidence is insufficient for this stronger claim."
    }
  ]
}
```

### `status` allowed values
- `supported`
- `provisional`
- `pending-evidence`
- `pending-execution`

## Section mapping

### Introduction
来源：动机、问题意识、应用场景、研究价值、discussion-derived scope notes

### Related Work
来源：verified papers、evidence-backed clusters、references map

### Method
来源：research design、变量、流程、假设、execution setup

### Experiments / Analysis
来源：真实运行结果、图表、表格、配置、failure-aware run records

### Discussion / Limitations
来源：结果解释、局限、失败记录、开放问题、provisional interpretations

### Conclusion
来源：已被 evidence / execution 支撑的结论

## Writing discipline

- 缺结果时，不得伪造结果段落
- 对没跑过的结果，直接写明不会补写没跑过的结果，不会伪造缺失实验
- 缺证据时，可以先留弱化版草稿，但要明确是 provisional
- 每轮进展后都应更新 draft，而不是拖到最后；遇到“慢慢写进论文”的要求时，要显式写出 `continuous manuscript compilation` / `不会把写作拖到最后`
- unsupported content 必须回路由到 evidence 或 execution，而不是悬空留着
- `provisional draft` 需要显式标明 `还不能算 fully reviewable` / `不是 full draft`

## Inline fallback

如果没有 persistent write 条件，回复中仍应保留与上面结构同构的信息：
- 章节草稿对应 `outline.md` / `sections/` / `draft.md`
- 文献回指对应 `references_map.json`
- discussion 转译对应 `discussion_to_text_map.json`
- claim 边界对应 `claim_status.json`
