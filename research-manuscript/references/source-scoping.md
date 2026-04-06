# Manuscript Source Scoping

`research-manuscript` 要持续编译论文，但只能基于当前明确可追溯的资产编译。

## Source scope rule

优先只从以下来源取材：
- 当前对话里明确给出的 discussion 内容
- 当前项目 / 当前工作目录下 `session/` 中的 evidence / design / execution 资产
- 用户本轮明确粘贴或指定的文献、结果、表格、段落素材

不要自动把别的项目目录、旧会话残留、记忆里的研究资产当成当前稿件素材。
如果当前任务没有明确指向某个已有项目，就不要擅自附着到无关目录。

## Forced draft-mode selection

每轮先判断三种模式之一，并在回复中显式标注：
- `reviewable draft`
- `provisional draft`
- `manuscript scaffold`

不要跳过 mode judgment。

## 1. Reviewable draft

适用：
- 已有较稳定的 motivation / evidence / design / results
- 核心 claim 基本都能回指到 evidence / execution

要求：
- 直接组织成可审稿件或接近可审的完整 section bundle
- 核心 claim 必须带 source mapping
- 不要用缺证据内容偷偷补齐完整感
- 如果仍缺实验结果，要直接写明不会补写没跑过的结果；必要时降级到 `provisional draft`

## 2. Provisional draft

适用：
- 已有部分 discussion 和设计
- 或有初步 evidence / execution 结果
- 但证据链或执行链仍不完整

要求：
- 可以先写出章节草稿
- 缺证据处明确标成 `provisional` / `pending-evidence` / `pending-execution`
- 语气弱化，不能写成强结论
- 要显式告诉后续 revision 应补 evidence 还是 execution
- 要显式写出这版 `还不能算 fully reviewable` / `不是 full draft`

## 3. Manuscript scaffold

适用：
- 只有研究动机、问题意识或少量讨论资产
- 当前还不足以形成可信 section draft

要求：
- 先产出 outline、section notes、discussion-to-text mapping
- 把空缺列出来
- 不伪装成已经有完整论文内容

## Asset mapping discipline

每次编译尽量写清：
- 哪些句子来自 discussion
- 哪些 claim 来自 verified literature
- 哪些结果描述来自真实 execution
- 哪些段落只是 provisional interpretation

当用户要求“哪些能写进摘要/引言/结果，哪些只能 provisional，哪些必须回去补强”时，要显式分层：
- `能写进...`
- `只能保留为 provisional claim`
- `不能直接写成结论，需回到 evidence / execution 补强`

## Workspace discipline

如果需要落盘，默认只写到当前工作目录下：
- `session/manuscript/outline.md`
- `session/manuscript/sections/`
- `session/manuscript/draft.md`
- `session/manuscript/references_map.json`
- `session/manuscript/discussion_to_text_map.json`
- `session/manuscript/claim_status.json`

如果当前目录没有 `session/`，就在当前目录初始化 manuscript 资产，不要跳到别的历史项目目录。

## Inline fallback

如果当前不能稳定写盘，仍然要在回复里给出同构 manuscript assets，而不是停在“等我能写文件再整理”。
