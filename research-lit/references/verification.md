# Verification Rules

本文件定义 `research-lit` 的真实性验证标准。任何论文在进入“代表论文”“研究方向依据”“研究空白分析”之前，都必须先过验证。

## Core principle

**没有完成验证的论文，不得作为可靠证据引用。**

如果检索结果看起来像真的，但无法验证，也要标记为 `verified: false`。

## Verification order

按以下优先级验证：

1. DOI 验证
2. arXiv ID 验证
3. 来源页面存在性验证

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
- 至少有可信标题、作者/年份、来源信息

### 不可进入后续分析的条目
以下任一情况均不可：
- `verified: false`
- 缺少足够元数据
- 无法确认具体论文页
- 只是模糊的二手提及

## Handling ambiguous matches

若出现以下情况，不要强行判定：
- 同名论文过多
- working paper 与 journal version 信息混淆
- 标题高度相似但作者不一致
- 年份不稳定且没有 DOI

此时做法：
- 标记为 uncertain or unverified
- 放入搜索日志
- 不纳入代表论文

## Reporting rule

向用户汇报时应区分：
- `verified papers`
- `candidate but unverified papers`

不要把二者混写。
