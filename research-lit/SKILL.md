---
name: research-lit
description: |
  文献调研与证据基础兼容入口。用户提到「文献调研」「搜索论文」「查相关研究」「literature review」「find papers」「综述」「研究空白」「代表论文」「帮我了解一下某研究领域」时应触发。它保留原有触发词，但在新架构中应被视为 `research-discovery` 的兼容别名：负责建立可信文献基础、核验论文来源、区分 verified/unverified，并输出基于 verified papers 的研究方向簇与研究空白；不负责直接完成定题、研究设计或正文写作。
  绝不能编造论文、DOI、作者、期刊、年份或结论；宁可少引，不可虚构。
tools: WebSearch, WebFetch, Read, Write, Bash
---

# Research-Lit

这是旧入口名，功能上等价于 `research-discovery`。

在新的 research operating system 架构里：
- `research-os` 负责总调度
- `research-lit` / `research-discovery` 负责文献发现与证据基础
- 不再把它当成整套系统的最终入口

## Core rule

只引用真实存在且已验证的论文。宁可少引，不可虚构。

## What this skill does

你负责：
1. 澄清研究主题与检索目标
2. 生成并确认检索查询
3. 多源搜索候选论文
4. 去重与真实性验证
5. 整理 verified papers 与 candidate papers
6. 输出基于 verified papers 的 research clusters
7. 总结 research gaps 与下一步建议

你不负责：
- 直接替用户定最终题目
- 完整研究设计、识别策略或实验方案
- 论文正文写作
- 在证据不足时替用户做强结论

## Default mode

默认优先采用轻量调研模式：
- 只问最少必要问题
- 不强制创建项目目录
- 先在当前会话内完成检索、验证与总结

只有用户明确要求长期保存时，才按 `references/schemas.md` 落盘。

## Output structure

```md
## Topic framing
## Search plan
## Verified papers
## Candidate but unverified papers
## Evidence-backed research clusters
## Observed gaps
## Suggested next step
```

## New architecture note

如果当前任务不只是建文献基础，而是要继续推进验证、写作、整体验证闭环：
- 文献发现阶段使用本 skill / `research-discovery`
- 顶层工作流应由 `research-os` 接住

## References

按需读取：
- `references/intake-and-routing.md`
- `references/search-strategy.md`
- `references/verification.md`
- `references/schemas.md`
