# Schemas

本文件定义 `research-lit` 在 persistent project mode 下写入的结构化数据格式。

## `session/index.json`

```json
{
  "project": "graph-gnn-interpretability",
  "domain_profile": "stem",
  "researcher_profile": {
    "academic_level": "masters",
    "year": "研一",
    "field": "computer science",
    "background": "有基础机器学习背景，刚进入图学习方向"
  },
  "created": "2026-03-31T10:00:00Z",
  "current_stage": "lit",
  "stages_completed": [],
  "last_updated": "2026-03-31T10:00:00Z",
  "output_language": "zh-CN"
}
```

## `session/lit/papers/<paper-slug>.json`

```json
{
  "title": "Towards Interpretable Graph Neural Networks",
  "authors": ["Last, F.", "Author, S."],
  "year": 2024,
  "doi": "10.1234/example-doi",
  "arxiv_id": null,
  "abstract": "...",
  "verified": true,
  "verification_method": "crossref",
  "verification_evidence": "Crossref DOI lookup matched title and year.",
  "open_access_pdf": "https://...",
  "pdf_status": "available",
  "citation_count": 42,
  "source": "semantic_scholar",
  "version_note": null,
  "tags": [
    {
      "concept": "graph explanation",
      "relevance": "核心支撑",
      "location": "Abstract",
      "quote": "...",
      "research_cluster": "interpretable GNN",
      "added_by": "research-lit"
    }
  ]
}
```

### `relevance` allowed values
- `核心支撑`
- `方法参考`
- `背景铺垫`
- `反驳对象`

## `session/lit/search_log.json`

```json
{
  "topic": "graph neural network interpretability",
  "queries": [
    {
      "query": "graph neural network interpretability review",
      "source": "semantic_scholar",
      "hits": 10,
      "selected_candidates": 4,
      "verified_count": 3,
      "notes": "1 paper dropped because DOI mismatch"
    }
  ],
  "updated_at": "2026-03-31T10:30:00Z"
}
```

## `session/lit/research_gaps.json`

```json
{
  "topic": "graph neural network interpretability",
  "dense_areas": [
    "post-hoc explanation for node classification"
  ],
  "underexplored_areas": [
    "interpretability under temporal graph settings"
  ],
  "emerging_crossovers": [
    "causal inference x graph explainability"
  ],
  "evidence_basis": "Derived only from verified papers collected in this session.",
  "updated_at": "2026-03-31T10:45:00Z"
}
```

## `session/lit/research_clusters.json`

```json
{
  "topic": "graph neural network interpretability",
  "research_clusters": [
    {
      "name": "Temporal graph explainability",
      "description": "把可解释性扩展到动态/时序图任务。",
      "representative_papers": [
        {
          "title": "Example Paper",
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
      ],
      "profile_fit_note": "对有图学习基础的硕士或博士更友好"
    }
  ],
  "updated_at": "2026-03-31T10:50:00Z"
}
```

## `session/lit/summary.md`

建议包含：
- Topic framing
- Search plan
- Verified papers
- Candidate but unverified papers
- Evidence-backed research clusters
- Observed gaps
- Suggested next step

## `session/diary.md`

建议追加一行：

```text
[2026-03-31] [research-lit] 完成文献调研。搜索 N 篇，验证通过 M 篇，整理出 K 个 research clusters。研究空白见 research_gaps.json。
```
