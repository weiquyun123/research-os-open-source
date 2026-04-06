# Schemas

本文件定义 `research-discovery` 在 persistent project mode 下写入的结构化数据格式。

统一写入目录为 `session/evidence/`。
如果当前环境不适合写盘，仍应在回复里按同构结构输出，而不是退回散文式总结。

## `session/evidence/papers/<paper-slug>.json`

```json
{
  "paper_slug": "towards-interpretable-graph-neural-networks",
  "title": "Towards Interpretable Graph Neural Networks",
  "authors": ["Last, F.", "Author, S."],
  "year": 2024,
  "doi": "10.1234/example-doi",
  "arxiv_id": null,
  "abstract": "...",
  "source": "semantic_scholar",
  "source_url": "https://...",
  "verified": true,
  "candidate_status": "verified",
  "verification_method": "doi-crossref",
  "verification_evidence": "Crossref DOI lookup matched title and year.",
  "open_access_pdf": "https://...",
  "pdf_status": "available",
  "citation_count": 42,
  "version_note": null,
  "thesis": "Shows how interpretable modules can be attached to graph models without fully discarding predictive performance.",
  "method_note": "Builds an explanation module around message-passing layers and evaluates explanation fidelity.",
  "why_it_matters": "Useful as a method baseline and for positioning interpretability claims in the current project.",
  "reusable_citation_note": "Can be cited when introducing interpretable GNN baselines and fidelity-oriented evaluation.",
  "manuscript_targets": [
    {
      "section": "related_work",
      "role": "task framing"
    },
    {
      "section": "method",
      "role": "baseline comparison"
    }
  ],
  "tags": [
    {
      "concept": "graph explanation",
      "relevance": "核心支撑",
      "location": "Abstract",
      "quote": "...",
      "research_cluster": "interpretable-gnn",
      "added_by": "research-discovery"
    }
  ]
}
```

### `candidate_status` allowed values
- `verified`
- `candidate_unverified`
- `uncertain`

### `relevance` allowed values
- `核心支撑`
- `方法参考`
- `背景铺垫`
- `反驳对象`

说明：
- verified 与 unverified 候选都可以存在 `papers/` 下
- 但只有 `verified: true` 的条目可以进入 cluster / gap 的支撑链路
- `thesis` / `method_note` / `why_it_matters` / `reusable_citation_note` / `manuscript_targets` 用于把 verified papers 资产化成可复用 literature cards，便于后续直接进入 manuscript 编译

## `session/evidence/search_log.json`

```json
{
  "topic": "graph neural network interpretability",
  "query_set": [
    {
      "query": "graph neural network interpretability review",
      "source": "semantic_scholar",
      "hits": 10,
      "selected_candidates": 4,
      "verified_count": 3,
      "notes": "1 paper dropped because DOI mismatch"
    }
  ],
  "candidate_paper_slugs": [
    "towards-interpretable-graph-neural-networks",
    "graph-explainability-review-2025"
  ],
  "verified_paper_slugs": [
    "towards-interpretable-graph-neural-networks"
  ],
  "updated_at": "2026-03-31T10:30:00Z"
}
```

## `session/evidence/clusters.json`

```json
{
  "topic": "graph neural network interpretability",
  "research_clusters": [
    {
      "cluster_id": "temporal-graph-explainability",
      "name": "Temporal graph explainability",
      "description": "把可解释性扩展到动态/时序图任务。",
      "representative_papers": [
        {
          "paper_slug": "example-paper",
          "why_it_matters": "Defines a transferable method baseline"
        }
      ],
      "observed_strengths": [
        "近年有增长趋势",
        "交叉性强"
      ],
      "observed_limits": [
        "任务定义尚不稳定",
        "实验成本偏高"
      ]
    }
  ],
  "evidence_basis": "Research clusters are synthesized only from verified papers referenced in support_map.json.",
  "updated_at": "2026-03-31T10:50:00Z"
}
```

## `session/evidence/gaps.json`

```json
{
  "topic": "graph neural network interpretability",
  "observed_gaps": [
    {
      "gap_id": "temporal-evaluation-gap",
      "name": "Temporal evaluation gap",
      "description": "时序图场景中的可解释性评测标准仍不稳定。",
      "why_underexplored": "现有 verified papers 多关注静态图任务，时序评测定义不统一。",
      "supporting_clusters": [
        "temporal-graph-explainability"
      ]
    }
  ],
  "dense_areas": [
    "post-hoc explanation for node classification"
  ],
  "updated_at": "2026-03-31T10:45:00Z"
}
```

## `session/evidence/support_map.json`

```json
{
  "topic": "graph neural network interpretability",
  "clusters": {
    "temporal-graph-explainability": [
      "example-paper",
      "another-example-paper"
    ]
  },
  "gaps": {
    "temporal-evaluation-gap": [
      "example-paper"
    ]
  },
  "rule": "Only verified paper_slugs may appear in this file.",
  "updated_at": "2026-03-31T10:55:00Z"
}
```

说明：
- `support_map.json` 是 cluster / gap 的证据回指层
- 其中只能出现 `verified: true` 的 `paper_slug`
- manuscript / review 阶段可以直接用它回查每个 cluster / gap 的证据基础

## `session/evidence/citation_memory.json`

```json
{
  "papers": [
    {
      "paper_slug": "towards-interpretable-graph-neural-networks",
      "citation_key": "Last2024InterpretableGNN",
      "status": "ready",
      "thesis": "Shows how interpretable modules can be attached to graph models without fully discarding predictive performance.",
      "method_note": "Builds an explanation module around message-passing layers and evaluates explanation fidelity.",
      "why_it_matters": "Useful as a method baseline and for positioning interpretability claims in the current project.",
      "reusable_citation_note": "Can be cited when introducing interpretable GNN baselines and fidelity-oriented evaluation.",
      "manuscript_targets": [
        {
          "section": "related_work",
          "role": "task framing"
        },
        {
          "section": "method",
          "role": "baseline comparison"
        }
      ]
    }
  ],
  "updated_at": "2026-03-31T11:00:00Z"
}
```

### `status` allowed values
- `ready`
- `provisional`

说明：
- `citation_memory.json` 是把 verified papers 压成后续可直接复用的 citation-ready notes
- 这里只保留可复用的文献卡片信息，不替代 `papers/<paper-slug>.json` 的原始验证记录
- manuscript worker 可以直接复用这里的 `reusable_citation_note` 与 `manuscript_targets`

## `session/evidence/summary.md`

建议包含：
- Topic framing
- Query set
- Verified papers
- Candidate but unverified papers
- Evidence-backed research clusters
- Observed gaps
- Support map
- Suggested next step

## Inline fallback

如果没有 persistent write 条件，回复中仍应保留与上面文件同构的信息：
- 论文条目对应 `papers/`
- 查询记录对应 `search_log.json`
- cluster / gap 对应 `clusters.json` 与 `gaps.json`
- 证据回指对应 `support_map.json`
- 总结段落对应 `summary.md`
