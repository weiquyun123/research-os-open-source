# Workflow Reference

本文件只保留 `research-lit` 作为兼容入口时的工作流说明。

在新架构里：
- `research-lit` 功能上等价于 `research-discovery`
- 不再单独承担长期项目总入口
- 不应再默认初始化旧式 `~/research/<project>/` 目录

## Compatibility workflow

1. 把用户请求当成文献发现 / 证据基础任务，而不是整套 research workflow
2. 优先沿用 `research-discovery` 的纪律：
   - 先设计查询
   - 区分 verified / unverified
   - 只基于 verified papers 做 synthesis
3. 如果用户真正需要的是定题、设计、执行或成稿，应明确 handoff 给：
   - `research-framing`
   - `research-design`
   - `research-exec`
   - `research-manuscript`
4. 如果需要长期项目沉淀，应由 `research-os` 统一决定 session 目录，而不是在此兼容入口各自定义目录约定

## Practical note

如果这里的细则与 `research-discovery` 冲突，以 `research-discovery` 和 `research-os` 的当前规则为准。
