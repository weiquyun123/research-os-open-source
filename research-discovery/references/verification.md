# Verification Rules

本文件定义 `research-discovery` 的真实性验证标准。任何论文在进入 `verified papers`、`research clusters`、`observed gaps`、`support map` 之前，都必须先过验证。

## Core principle

**没有完成验证的论文，不得作为可靠证据引用。**

如果检索结果看起来像真的，但无法验证，也要标记为 `verified: false`，并保留在 `candidate but unverified papers`。

## Verification order

按以下优先级验证：

1. DOI 验证
2. arXiv ID 验证
3. 来源页面存在性验证

停止规则：
- 单个候选最多一次主验证 + 一次补验证
- 两个可信来源仍无法稳定对上元数据，就标记为 `candidate_unverified`
- 不为了核实单条候选而拖住整轮 evidence bundle 输出

## 1. DOI verification

当论文有 DOI 时：
- 调用 `https://api.crossref.org/works/<DOI>`
- 读取返回的标题、作者、年份
- 与候选记录做一致性检查

### Pass conditions
至少满足：
- 标题高度一致（去标点、转小写后相似度高）
- 年份误差不超过 1 年
- 返回记录不是完全不同主题的论文

### Fail conditions
任一情况出现即可判定不通过：
- Crossref 无该 DOI
- 标题明显不符
- 年份严重不符
- DOI 指向完全不同的文章

## 2. arXiv verification

当没有 DOI 但有 arXiv ID 时：
- 访问 `https://arxiv.org/abs/<arxiv-id>`
- 检查标题是否匹配
- 检查作者是否大致一致

若页面存在且标题匹配，可视为验证通过。

## 3. Source page verification

对于其他来源：
- 用 WebFetch 打开论文落地页
- 确认标题存在
- 最好还能确认作者、年份或摘要片段

如果只是搜索结果页、聚合页、无法定位到具体论文，不算验证通过。

## Evidence quality

验证证据强弱排序：
1. DOI → Crossref 命中
2. arXiv abs 页面命中
3. 出版商 / SSRN / NBER / 官方论文页命中
4. 仅搜索摘要页或二级聚合页

第 4 类只能做候选线索，不能直接作为 verified evidence。

## Use in downstream analysis

### 可以进入后续分析的条目
必须满足：
- `verified: true`
- 至少有可信标题、作者 / 年份、来源信息
- 能写入 `session/evidence/papers/<paper-slug>.json`

### 不可进入后续分析的条目
以下任一情况均不可：
- `verified: false`
- 缺少足够元数据
- 无法确认具体论文页
- 只是模糊的二手提及

## Support-map contract

`research clusters` 与 `observed gaps` 的支撑链必须可回查。

具体规则：
- `support_map.json` 中只能出现 `verified: true` 的 `paper_slug`
- unverified / uncertain 条目不得进入 `support_map.json`
- cluster / gap 若无法回指到 verified papers，就不能写成 evidence-backed judgment
- unverified 条目只能保留在 `candidate but unverified papers` 或 `search_log.json`

## Handling ambiguous matches

若出现以下情况，不要强行判定：
- 同名论文过多
- working paper 与 journal version 信息混淆
- 标题高度相似但作者不一致
- 年份不稳定且没有 DOI

此时做法：
- 标记为 uncertain or unverified
- 放入搜索日志
- 不纳入 representative papers
- 不纳入 `support_map`

## Reporting rule

向用户汇报时应区分：
- `verified papers`
- `candidate but unverified papers`

不要把二者混写。

如果用户要求后续 manuscript 可直接复用，至少要让输出能一一映射到：
- `papers/`
- `search_log.json`
- `clusters.json`
- `gaps.json`
- `support_map.json`
- `summary.md`
