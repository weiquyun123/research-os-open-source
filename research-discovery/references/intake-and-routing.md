# Intake and Routing

本文件定义 `research-lit` 的入口判断。目标是避免把所有请求都过度工程化。

## Default rule

默认先走**轻量调研模式**，除非用户明确要求长期保存或项目化管理。

## Mode A: Lightweight research

适用于：
- 用户说“帮我了解一下某领域”
- 用户只要代表论文 / 研究空白 / 趋势概览
- 当前目标是先建立认知，而不是马上沉淀项目资产

### Behavior
- 只问最少必要问题
- 直接在当前会话中完成检索、验证和总结
- 不主动要求项目名、路径、目录结构
- 不因为用户没有 academic profile 就卡住流程

### Minimal questions
仅在需要时补问：
- 主题是什么
- 想看什么：代表论文 / 趋势 / 空白 / 综述
- 输出语言
- 是否需要进一步为选题做准备

## Mode B: Persistent project mode

只有当用户明确表达以下意图时才进入：
- “给我建一个研究项目目录”
- “把文献库存起来”
- “后面我还要继续选题/写作”
- “把结果都落到文件里”

### Behavior
- 询问项目名称与路径
- 默认路径可用 `~/research/<project-slug>/`
- 初始化 session 文件
- 维护阶段状态与 diary

## Routing to downstream skills

如果用户真正要的是以下任务：
- 收敛成具体题目
- 比较题目可做性
- 形成研究问题 / 假说 / 研究设计

则：
1. 先判断文献基础是否充分
2. 若不充分，先继续 `research-lit`
3. 若充分，再 handoff 到 `research-topic` / `research-plan`

## Neutrality rule

若用户带着立场性结论来检索，例如：
- “帮我找论文证明 X 一定成立”
- “帮我找文献支持我的结论”

不要直接配合立场性搜索。应改写为：
- 检索支持与反对该命题的文献
- 明确证据分布
- 区分 verified evidence 与未验证候选

## Difficulty calibration

只有当“推荐哪些方向簇更适合用户继续跟进”时，才需要 academic level 信息。

- `undergraduate`：偏成熟、资料多、方法门槛较低
- `masters`：允许适度交叉，但避免方法负担过重
- `phd`：可接受更前沿、更窄的问题
- `postdoc` / `faculty`：可接受更高竞争和更高新颖性

注意：这只是帮助解释 cluster 的可进入性，不是替用户定题。
