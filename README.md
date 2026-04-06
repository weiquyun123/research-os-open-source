# 研流 OS（Research Flow OS）

> 由 William Yun 设计与维护  
> 面向 Claude Code 的多技能研究工作流系统。  
> 把模糊研究需求持续推进为：**可信证据、研究设计、执行验证、论文资产**。

这是 `research-os` 及其子 skills 的开源发布副本，适合：
- 直接安装到自己的 Claude Code 中使用
- 作为研究型 agent / skill 的参考实现
- 在此基础上继续改造你的研究工作流

---

## 它能做什么

这套系统不是单个 prompt，而是一组按研究阶段拆分的技能：

- **`research-os`**：顶层 orchestrator，负责判断当前所处阶段并继续推进
- **`research-framing`**：把模糊想法收敛为可研究的问题
- **`research-discovery`**：检索并核验文献，构建最小可信 evidence bundle
- **`research-design`**：把问题转成可验证的研究设计
- **`research-exec`**：产出执行、验证、结果与失败记录
- **`research-manuscript`**：把讨论、证据、设计、结果持续编译成论文素材
- **`research-lit`**：文献调研兼容别名入口，功能上等价于 `research-discovery`

一句话概括：**它让“做研究”从零散问答，变成带状态、带边界、可持续推进的工作流。**

---

## 适合谁用

适合下面这类用户：
- 想在 Claude Code 里搭自己的研究工作流
- 想让 AI 帮你持续推进选题、文献、设计、实验、写作
- 想参考一个更工程化的 multi-skill research system
- 想做研究型 agent，而不是只写单轮 prompt

---

## 最适合的学科方向

这套 skill 并不是只适合单一学科；它最适合的是**需要把“选题—文献—设计—验证—写作”串成连续流程**的研究场景。

### 理工科

更适合这类方向：
- 计算机科学 / AI / 数据科学
- 信息科学 / 软件工程
- 工业工程 / 运筹优化
- 生物信息 / 计算生物
- 环境科学 / 能源系统研究
- 金融工程 / 量化研究
- 管理科学中偏实证、建模、因果识别的方向

| 功能 | 对理工科主要用来做什么 |
|---|---|
| `research-framing` | 把模糊想法收敛成可验证的问题与研究假设 |
| `research-discovery` | 找相关论文、核验引用、整理已有方法与研究空白 |
| `research-design` | 设计变量、方法、baseline、ablation、robustness |
| `research-exec` | 写最小验证代码、跑 demo / 实验、整理结果与 failure log |
| `research-manuscript` | 把方法、实验、结果、局限整理成论文素材或初稿 |
| `research-os` | 把前面几步串成连续推进的研究工作流 |

一句话理解：**对理工科，它最像“文献 + 实验设计 + 最小验证 + 论文编译”的研究助手。**

### 人文社科

更适合这类方向：
- 经济学
- 金融学
- 管理学
- 公共政策 / 公共管理
- 社会学
- 政治学 / 国际关系
- 教育学
- 传播学 / 新闻学
- 法学（偏文献整理、制度比较、政策分析）
- 历史 / 哲学 / 人文研究中偏综述与问题收敛的方向

| 功能 | 对人文社科主要用来做什么 |
|---|---|
| `research-framing` | 把宽泛议题收敛成更像论文题目的研究问题 |
| `research-discovery` | 建立可信文献基础，整理研究脉络、代表观点与研究空白 |
| `research-design` | 搭建实证设计、案例研究、比较研究或机制分析框架 |
| `research-exec` | 做最小分析、表格整理、文本材料处理，或形成 execution-ready plan |
| `research-manuscript` | 持续把讨论、综述、理论框架、研究假设编译成论文文字 |
| `research-os` | 把选题、文献、设计与写作串成一条连续工作流 |

一句话理解：**对人文社科，它最像“选题收敛 + 文献综述 + 研究框架搭建 + 论文初稿编译”的研究助手。**

---

## 快速开始

### 1）克隆仓库

```bash
git clone https://github.com/weiquyun123/research-os-open-source.git
cd research-os-open-source
```

### 2）把 skills 安装到 Claude Code

先确保本地有 Claude Code 的个人 skills 目录：

```bash
mkdir -p ~/.claude/skills
```

然后把每个 skill 目录复制进去：

```bash
cp -R research-os ~/.claude/skills/
cp -R research-framing ~/.claude/skills/
cp -R research-discovery ~/.claude/skills/
cp -R research-design ~/.claude/skills/
cp -R research-exec ~/.claude/skills/
cp -R research-manuscript ~/.claude/skills/
cp -R research-lit ~/.claude/skills/
```

安装完成后，目录结构应类似于：

```text
~/.claude/skills/research-os/SKILL.md
~/.claude/skills/research-framing/SKILL.md
~/.claude/skills/research-discovery/SKILL.md
...
```

### 3）在 Claude Code 里测试

进入 Claude Code 后，可以直接用 slash command 触发：

```text
/research-os
/research-discovery
/research-design
```

通常不需要重启。当前 Claude Code 对 `~/.claude/skills/` 和项目内 `.claude/skills/` 的 skill 改动通常支持热加载；如果本地环境没有立即刷新，再重开一次 Claude Code 即可。

---

## 另一种安装方式：项目内安装

如果你不想全局安装，也可以只在某个项目里使用：

```text
<project>/.claude/skills/research-os/SKILL.md
```

也就是把这些目录复制到项目内的 `.claude/skills/` 下。这样这些 skills 只在该项目生效。

---

## 开发者安装方式：软链接

如果你准备长期维护或二次开发，这种方式更方便：

```bash
ln -s /path/to/repo/research-os ~/.claude/skills/research-os
ln -s /path/to/repo/research-framing ~/.claude/skills/research-framing
ln -s /path/to/repo/research-discovery ~/.claude/skills/research-discovery
ln -s /path/to/repo/research-design ~/.claude/skills/research-design
ln -s /path/to/repo/research-exec ~/.claude/skills/research-exec
ln -s /path/to/repo/research-manuscript ~/.claude/skills/research-manuscript
ln -s /path/to/repo/research-lit ~/.claude/skills/research-lit
```

这样你在仓库里改 `SKILL.md` 或 `references/`，Claude Code 就能直接读到最新版本。

---

## 技能拓扑

```text
research-os
├── research-framing
├── research-discovery（兼容别名：research-lit）
├── research-design
├── research-exec
└── research-manuscript
```

---

## 每个 skill 分别做什么

### `research-os`
- 维护共享 research state
- 判断当前应该进入 framing、discovery、design、execution 还是 manuscript
- 显式保留 current stage、active assets、latest decision、next action 等 continuity
- 在没有 major fork 时默认持续推进

### `research-framing`
- 把模糊方向收敛成候选研究问题
- 比较 novelty、scope、feasibility、evidence readiness
- 输出推荐 framing、风险与下一步

### `research-discovery`
- 以 verification-first 的方式搜索和核验外部文献
- 严格区分 verified papers 与 unverified candidates
- 输出 clusters、gaps、support map、citation-ready notes
- 只允许 verified papers 支撑 cluster / gap 判断

### `research-design`
- 把问题转成可验证的研究设计
- 明确数据需求、变量、方法、baseline、ablation、robustness
- 显式写出 risk 与 fallback

### `research-exec`
- 产出 execution bundle，而不只是建议
- 区分 `real execution`、`demo execution`、`execution-ready plan`
- 把 processing artifact、validation artifact、run record、result summary、failure log 当作一等产物

### `research-manuscript`
- 持续编译 discussion、evidence、design、execution 为 manuscript assets
- 区分 supported / provisional / pending-evidence / pending-execution
- 保持 source mapping 与 section-level material 的可追溯性

### `research-lit`
- 旧入口名，用于兼容触发词
- 在新架构里等价于 `research-discovery`

---

## 仓库里有什么

每个 skill 目录都包含：
- `SKILL.md` —— 技能契约
- `references/` —— 规则、参考说明、边界文档
- `evals/evals.json` —— 对应的评测定义

此外还包含：
- `qa/summary.md` —— 脱敏后的 benchmark / QA 摘要
- `examples/` —— 脱敏示例
- `docs/` —— 架构与 skill 组合说明
- `CONTRIBUTING.md` —— 贡献说明
- `SECURITY.md` —— 安全说明

---

## 推荐使用方式

1. 先读 `research-os/SKILL.md`，理解顶层调度逻辑
2. 再看各 worker 的 `SKILL.md`，理解阶段边界
3. 按你的领域改对应 skill 的 `references/`
4. 需要回归检查时，再看 `evals/evals.json`

---

## 典型工作流

1. 用 `research-os` 接住一个模糊研究需求
2. 题目不清楚时，进入 `research-framing`
3. 缺证据基础时，进入 `research-discovery` / `research-lit`
4. 问题清楚后，进入 `research-design`
5. 能开始最小验证时，进入 `research-exec`
6. 有了 discussion / evidence / results 后，持续进入 `research-manuscript`

---

## 质量与安全边界

- verified literature 与 unverified literature 必须严格分离
- unsupported claims 不能被包装成事实
- execution claims 必须来自真实运行，而不是想象结果
- manuscript 中的强结论必须回指到 evidence 或 execution
- 本开源包中的 benchmark / QA 内容已脱敏，不包含本地绝对路径或私有运行痕迹

---

## 这个开源包刻意不包含什么

下面这些内容被有意排除：
- 本地 workspace 全量运行产物
- session 级研究资产
- 私有日志与临时文件
- 机器绝对路径
- 原始 benchmark workspaces
- 一次性、噪声较高的本地试验痕迹

---

## 当前已知边界

- 自动下载 PDF 到本地，还不是硬性 release contract
- passage-level 本地检索还没有完全产品化
- 当前公开的是“可复用 skill stack + 文档 + 脱敏 QA 摘要”，不是完整私有研究运行环境

---

## 相关文档

- `DISCLAIMER.md`
- `PACKAGING_NOTES.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `docs/architecture.md`
- `docs/skill-composition.md`
- `qa/summary.md`
- `examples/README.md`

---

## Author

William Yun

Focused on AI-native research workflows, agent systems, and practical research infrastructure.
