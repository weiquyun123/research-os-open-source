# Search Strategy

本文件定义 `research-lit` 的检索策略。目标是让 skill 先建立可信证据基础，而不是直接输出泛泛常识。

## 1. Query generation

默认生成 4-6 条查询，优先英文，可附中文说明。至少覆盖：
1. 核心主题表达
2. 关键机制 / 方法词
3. 近 3 年 review / survey
4. 相邻交叉方向

第一轮 hard cap：
- 不要超过 6 条 query
- 宽题目先保留代表性，不追求第一轮覆盖完整子领域
- 第一轮只允许一次 adjacent expansion，不做递归扩展

### Examples
- `graph neural network interpretability review`
- `digital payment behavioral economics field experiment`
- `ESG bond market pricing survey`
- `platform labor gender care work literature review`

## 2. Core sources

### Semantic Scholar
默认通用学术底层源。

优先抓取：
- title
- year
- authors
- abstract
- externalIds
- openAccessPdf
- citationCount

### Crossref
用于 DOI 交叉验证和元数据确认。

## 3. Domain routing

### STEM
可优先加入：
- arXiv
- PubMed
- IEEE

### Economics / Finance
可优先加入：
- SSRN
- NBER
- RePEc

### Social Science
可优先加入：
- SSRN
- JSTOR
- Google Scholar 辅助定位

### Humanities
可优先加入：
- JSTOR
- Project MUSE
- PhilPapers

注意：不同领域对“working paper”的接受度不同。经济、金融、社科中 working paper 可能很重要，但仍要区分其版本状态。

## 4. Candidate collection

搜索的目标不是一次就得到结论，而是形成候选池。

第一轮候选池控制：
- 优先收敛到 3-5 篇最值得验证的高相关候选
- 先用 1-2 个核心来源拿到可验证条目，再决定是否需要补源
- 如果已经形成最小可信 evidence bundle，就先停，不继续横向扫库

对每条 query 记录：
- 来源
- 命中数量
- 初步选入的 candidate 数量
- 后续验证通过数量

## 5. Deduplication

去重优先级：
1. DOI 完全一致
2. arXiv ID 一致
3. 归一化标题高度相似
4. 标题相似且作者 / 年份接近

若同时存在 working paper 和 journal version：
- 正式发表版优先作为主记录
- working paper 可保留为补充线索，但要注明版本关系

## 6. Cluster synthesis rule

研究方向综合时，只允许基于 verified papers 形成：
- evidence-backed research clusters
- dense areas
- observed gaps

不要在证据稀薄时强行总结研究图谱。

## 7. Output discipline

默认输出要区分：
- verified papers
- candidate but unverified papers
- evidence-backed clusters

如果验证通过论文太少，应明确说：
- 当前只能给出候选线索
- 还不足以支持稳健的 cluster / gap 判断
