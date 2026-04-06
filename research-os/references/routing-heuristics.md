# Routing Heuristics

本文件定义 `research-os` 在 MVP 阶段如何决定下一步优先调用哪类 worker 思路。

## Route to discovery when
- 用户要文献综述、代表论文、研究空白
- 用户给出了一篇可疑论文，需要先验真
- 当前 claim 缺少 literature support
- 想继续定题，但证据基础仍太薄

## Route to framing when
- 用户有兴趣方向，但问题仍太宽
- 已经聊出几个可能切口，需要收敛成候选题目/问题
- 需要比较 novelty、scope、feasibility

## Route to design when
- 题目或命题已经相对清楚
- 需要明确变量、数据、方法、baseline、ablation、robustness
- 用户问“这个具体怎么做”且答案不应只是口头建议

## Route to exec when
- 已经有待验证命题
- 可以通过代码/分析快速做 MVP 检验
- 用户希望直接看到图表、表格、结果摘要再决策

## Route to manuscript when
- 已经有较稳定的 motivation / evidence / design / results
- 用户要求生成初稿、更新章节、整理 academic prose
- 某部分内容已经足够写成可审文字

## Route to review when
- 用户要求检查论证漏洞
- 需要检查 claim 与 evidence 是否对齐
- 需要生成 revision list

## Priority order

当多条路线都可走时，优先级大致为：
1. 先补 blocking gap
2. 再做能产生最大新信息的动作
3. 再做能直接形成交付物的动作

## MVP shortcut

在第一版中，如果 framing/design worker 尚不够细化：
- `research-os` 可以先自行执行 framing/design 思维框架
- 但结构上仍要保留独立 worker 边界，避免未来再塌回单体 skill
