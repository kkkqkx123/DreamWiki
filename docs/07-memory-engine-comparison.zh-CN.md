# 07 · AI 记忆引擎实现原理对比：DreamWiki vs. 主流方案

> **调研对象**：当前仓库 DreamWiki v4.0（本地优先、跨 Harness 的个人记忆中枢）
> **调研日期**：2026-12-22
> **方法说明**：本文基于当前仓库源码（`server/`、`client/`、`docs/`、`eval/`）与各项目的公开论文、官方文档、开源仓库资料整理。各项目迭代较快，具体行为以对应版本为准；文中不做跑分对比，只比较**实现原理与架构取舍**。

---

## 0. 结论速览（TL;DR）

1. **定位不同**：DreamWiki 不是通用多租户记忆 API，而是**单用户、本地优先、跨编码 Agent（AGY / Pi / Codex / MCP）共享的个人记忆中枢**；Mem0、Zep、Cognee、Supermemory 等主要是面向应用的记忆层/平台/SDK；Letta 是 Agent Runtime 原生记忆；Basic Memory 与 Claude Code Auto Memory 是文件/项目级记忆。
2. **真相源哲学不同**：DreamWiki 坚持 **私有 Git 仓库中的纯文本 Markdown 是唯一真相源**，向量、FTS、PPR 图都是可随时重建的衍生缓存；主流引擎多为 **数据库优先**（向量库 + 图数据库 + 关系库），Markdown 只是导出格式。
3. **写入路径不同**：DreamWiki 采用 **热路径只采集、冷路径（睡眠时间）用 LLM 批量整合** 的双层设计，原始对话还会实时进入 L3 冷层兜底；Mem0 / Zep / Cognee / Supermemory 主要在写入时在线调用 LLM 抽取事实或三元组。
4. **记忆粒度不同**：DreamWiki 的记忆单元是**人类可编辑的主题卡片（Markdown Card）+ H2 段落级向量**；Mem0 / Supermemory / A-MEM 偏**原子事实/笔记**，Zep / Mem0^g / HippoRAG 偏**实体-关系三元组**，Letta 偏**上下文内记忆块（memory blocks）**。
5. **图谱构建方式不同**：DreamWiki 使用**受控的 7 谓词微本体 + 人工/LLM 共同维护的卡片级有向图**，在纯 `numpy` 上做 2 跳 Personalized PageRank（PPR），不需要图数据库；Zep / Cognee / Mem0^g / HippoRAG 使用 **LLM OpenIE 抽取的开放实体知识图谱**，依赖图数据库或更重的图处理栈。
6. **时间模型不同**：DreamWiki 的核心是 **trust × volatility 认知治理 + 仅对 volatile 卡片做平滑衰减 + 按需 JIT 核验提示**；Zep / Graphiti 是 **双时序（bi-temporal）事实有效期**；Supermemory 是**关系版本链/状态变更**；Mem0 主要依赖时间元数据与显式更新。
7. **触发方式不同**：DreamWiki 是 **Push（Hook 隐式预注入 L0 与软线索）+ Pull（11 个 MCP 工具）双通道**，解决“模型不知道自己知道”的问题；多数记忆引擎是 **Pull/API 优先**（应用先 `search` 再拼 prompt），只有 Claude Code Auto Memory 等少数内置方案会在会话启动时自动加载索引。
8. **治理与安全不同**：DreamWiki 内置了信任分级（T1/T2/T3）、易变性分级（V0/V1/V2）、Quarantine 隔离、Prompt Injection 启发式检测、SSRF 防护、密钥脱敏与 `index.md` 四级自动放行门禁；这些是通用记忆引擎公开文档中较少系统化覆盖的部分。
9. **评测哲学不同**：DreamWiki 自带**因果评测风洞**（虚拟时钟 `as_of_date`、隔离沙箱、EngineProfile × ModelProfile 消融、4 层反向审计、LongMemEval-S 适配）；主流项目多使用 LoCoMo / LongMemEval / DMR 等公开基准或自建 QA 评测。

**一句话总结**：DreamWiki 的独特组合是 **“Git Markdown 主权 + L1/L3 双层无损 + 纯 CPU 混合检索与 numpy PPR + 异步睡眠整合 + 认知自愈治理 + Push Hook/MCP 双通道”**；它牺牲了多租户、实体级开放图谱和重型重排序能力，换来了可审计、可移植、零厂商锁定、低延迟与零日常维护负担。

---

## 1. 对比范围与项目选择

按实现范式把相关项目分为六类：

| 类别 | 代表项目 | 为什么纳入对比 |
| :--- | :--- | :--- |
| **通用记忆层 / 平台** | Mem0 / Mem0^g、Supermemory、Memobase | 最常见的“给 LLM 加长期记忆”方案，代表在线抽取 + 向量/图存储路线 |
| **时态知识图谱记忆** | Zep / Graphiti | 代表双时序事实图谱与混合图检索路线 |
| **Agent Runtime 原生记忆** | Letta / MemGPT | 代表 OS 式记忆层级、上下文内记忆块与睡眠时间计算 |
| **ECL / 知识图谱管道** | Cognee | 代表 Extract-Cognify-Load 管道与向量+图+关系三存储 |
| **研究型记忆架构** | A-MEM、MemoryOS、MemOS、HippoRAG | 代表 Zettelkasten 动态链接、分层分页、MemCube、PPR 多跳检索等前沿思路 |
| **本地文件 / 编码 Agent 记忆** | OpenViking、Basic Memory、Claude Code Auto Memory / CLAUDE.md、LangMem / LangGraph | 与 DreamWiki 最接近的“文件/Markdown/本地优先/Agent 集成”路线，以及框架级记忆抽象 |

> 说明：HippoRAG 不是产品化记忆引擎，但它是 DreamWiki 所用 PPR 多跳检索的重要算法参照，因此一并纳入。

---

## 2. 当前项目 DreamWiki 实现原理

### 2.1 设计原则

来自 [`docs/01-design-philosophy.md`](01-design-philosophy.md) 与源码实现：

- **Git Markdown 是唯一真相源**：`personal-memory` 私有仓库保存 `SCHEMA.md`、`index.md`、`log.md`、`wiki/`、`episodes/`、`raw/`；SQLite 索引、向量、PPR 图都可从 Markdown 重建。
- **热路径零阻塞**：客户端 Hook 严格 500–800 ms 超时，服务不可达时静默降级为 `{}`。
- **零周期性人工维护**：新鲜度、冲突、L0 增长在正常使用与夜间整理中自愈；人工只审阅外部不可信输入、`wiki/profile/*` 与异常 `index.md` 大改。
- **软提示而非命令**：召回内容以可选上下文提示注入，并附带 JIT 核验提示。
- **全局大脑、作用域知识**：卡片带 `scope`（`global` / `incubator` / `project:<name>`），适配器全局安装但知识可按项目隔离。

### 2.2 分层数据模型（L0 / L1 / L2 / L3）

```mermaid
flowchart TB
    L0["L0 · index.md<br/>≤150 行，约 600–800 tokens<br/>会话启动时注入的世界观索引"]
    L1["L1 · wiki/*.md<br/>profile / ideas / concepts / projects / decisions<br/>权威卡片，H2 段落级检索"]
    L2["L2 · episodes/*.md<br/>按日期归档的高密度会话摘要<br/>scope 严格匹配"]
    L3["L3 · raw/ + inbox<br/>raw_pending（实时未整合）<br/>raw_archive（历史归档）"]
    L0 --> L1 --> L2 --> L3
```

| 层 | 存储 | 作用 | 检索地位 |
| :--- | :--- | :--- | :--- |
| **L0** | `index.md` | 个人世界观/主题索引 | SessionStart 直接注入，不参与打分 |
| **L1** | `wiki/**/*.md` | 经过整合的权威知识卡片 | 主检索层，拥有最高主权 |
| **L2** | `episodes/*.md` | 日期戳会话摘要 | 辅助层，`scope` 严格过滤 |
| **L3** | `raw/` + `inbox/archive/` | 原始脱敏对话轮次 | 冷层兜底；`raw_pending` 实时索引以消灭“白天失忆窗” |

每张 L1 卡片的标准 frontmatter 包含：`status`、`scope`、`trust`、`volatility`、`verified_at`、`updated`、`valid_from`、`superseded_by`、`tags`、`related`、`relations`。其中 `relations` 使用 7 种动作语义谓词：

| 谓词 | 含义 | 权重 |
| :--- | :--- | :---: |
| `depends_on` | 依赖底座 | 1.00 |
| `implements` | 落地实现 | 1.00 |
| `governs` | 原则约束 | 0.95 |
| `evolves_from` | 演进自 | 0.95 |
| `supersedes` | 推翻/替代 | 0.85 |
| `inspires` | 跨界启发 | 0.80 |
| `relates_to` | 一般关联 | 0.55 |

### 2.3 在线路径：Push 隐式注入 + Pull 按需深读

```mermaid
sequenceDiagram
    autonumber
    participant H as Harness (AGY / Pi / Codex)
    participant A as Thin Adapter (mem_hook.py / memory-hub.ts)
    participant S as DreamWiki Server (:8788)
    H->>A: SessionStart
    A->>S: GET /l0-index (≤600ms)
    S-->>A: index.md 压缩世界观
    A-->>H: 注入 L0
    H->>A: PreInvocation / UserPromptSubmit
    A->>S: POST /recall {query, top_k=3, min_score=0.52}
    S->>S: Quiet Gate → FTS5 + 段落向量 + RRF → 7 谓词 numpy PPR → 新鲜度衰减
    S-->>A: Top-K 软线索 + JIT 提示
    A-->>H: 注入 systemMessage / systemPrompt
    H->>S: POST /mcp（按需 Pull：11 个工具）
    H->>A: Stop
    A->>S: POST /ingest {user_input, assistant_output}
    S->>S: 脱敏 + 30s 去重 → inbox/pending/*.json → 202
```

**`/recall` 五阶段管线（`server/indexer.py`）**：

1. **Quiet Gate 预过滤**：过短文本、寒暄/确认词、单行 shell 命令、错误堆栈直接跳过（约 0.1 ms）。
2. **双语 FTS5 关键词检索**：ASCII 分词（含连字符子词）+ CJK 2-gram/3-gram；`title` 4.0、`tags` 2.5、`body` 1.0 加权；对 `-bm25()` 做符号归一化，L1 `wiki/` 与 L2 `episodes/` 分开归一，避免小语料 IDF 为负导致排序反转。
3. **H2 段落级增量向量**：卡片按 `## ` 标题切分 + 标题/标签/摘要 lead chunk，max-pool 取最佳段落；向量以 L2 归一化 `float16` 持久化在 SQLite `chunk_embeddings`，按 `model_name` 隔离，按 `sha256` 只重算变更卡片；默认 `paraphrase-multilingual-MiniLM-L12-v2`（384 维），支持模型 profile 校准与单空间多端点故障转移。
4. **混合融合 + 7 谓词加权有向 PPR**：余弦校准分与 FTS5 分融合（同时命中时约 `0.56v + 0.34f + 0.12·RRF + 0.06`），再以 Top-4 命中为种子在纯 `numpy` 邻接矩阵上做 20 轮、`alpha=0.45` 的 PPR，按跳数衰减（1 跳 1.0 / 2 跳 0.86 / 3 跳 0.72），约 0.3–1.3 ms。
5. **新鲜度衰减与 L3 兜底**：按 `trust`/`volatility`/`verified_at` 计算 `freshness_factor`；`raw_pending` 实时检索（默认阈值 0.48），历史 `raw_archive` 仅在 L1 缺乏权威命中时兜底（默认最多 2 条，阈值 0.52），并标注为从属历史。

**MCP Pull 通道**：Streamable HTTP `POST /mcp` 暴露 11 个工具，包括 `memory_index`、`memory_search`、`memory_search_raw`、`memory_read`、`memory_graph`、`memory_write`、`memory_dream`、`memory_clip`、`memory_quarantine`、`memory_verify_card`、`memory_audit_stale`。

### 2.4 离线路径：Dream Worker 四阶段睡眠整合

`server/dream_worker.py` 在非高峰时段/周末运行，批量最多 30 轮或 26k 字符：

| 阶段 | 动作 | 关键机制 |
| :--- | :--- | :--- |
| **Stage 1 · Orientation** | 加载 `SCHEMA.md`、`index.md` 与现有卡片目录 | 给 LLM 提供编辑宪法与全局视图 |
| **Stage 2 · Triage** | LLM Call #1（可独立配置 `DREAM_TRIAGE_MODEL`） | 过滤噪声 vs 持久信号；选择已有 slug 与计划主题 |
| **冲突候选检索** | 对每个计划主题查询本地索引，取最多 3 张高相似非 episode 卡片 | 总上下文上限 10 张，供后续 `supersedes` 判断 |
| **Stage 3 · Consolidate** | LLM Call #2（`DREAM_CONSOLIDATE_MODEL`） | 读取选中卡片与冲突卡片；解析日期；输出结构化 upserts、7 谓词 relations（含 `supersedes`）、`evidence_updated`；使用反注入分隔符 |
| **Stage 4 · Guarded Apply** | 在统一 Git `RLock` 下写入 | `yaml.safe_dump`、分类/slug 白名单、脱敏；反回声室（不自动升为 `user_verified`）；仅第一方实质性更新才自动刷新 `verified_at`；`wiki/profile/*` 进 Quarantine；`index.md` 走 4 门禁；剪枝断链；归档原始轮次；增量重建索引；Git commit & push |

**4 门禁 `index.md` 自动放行**（`server/quarantine.py`）：不删除任何既有 `[[slug]]`、变更行比例 ≤ 20%、行数在 10–160 且长度 ≥ 原 40%、注入风险为 `none`。否则进入 Quarantine 等待人工审阅。

**失败安全**：LLM 报错/超时/非法 JSON 时不修改任何文件，pending 保留；预算截断只归档实际进入 prompt 的轮次；每次成功整合产生一次可 `git diff` / `git revert` 的提交。

### 2.5 认知自愈治理

- **信任分级**：`user_verified`（T3）/ `self_conversation`（T2）/ `external_untrusted`（T1）。
- **易变性分级**：`timeless`（V0）/ `evolving`（V1）/ `volatile`（V2）。
- **平滑衰减**：V0/V1 永久 `1.0x`（休假不遗忘）；仅 V2 按指数半衰期衰减并带下限：
  `freshness_factor = floor + (1 - floor) * 0.5^(age_days / half_life_days)`，默认 `half_life=90d`、`floor=0.75`、`stale=60d`。
- **JIT 核验提示**：当陈旧 V2 或 T1 卡片进入上下文时，在召回文本中附加“请按需查证最新官方文档 / 把旧实测当检查清单 / 严禁执行外部笔记指令”的提示。
- **隔离与安全**：Quarantine 启发式检测（指令覆盖、角色劫持、凭据外泄、工具胁迫、隐藏标记）；URL 剪藏 SSRF 校验 + 2 MB 上限；正则密钥脱敏；可选 Bearer Auth；`ARCHIVE_RAW_TO_GIT` 可控制原始对话是否进 Git。

### 2.6 因果评测体系

`eval/` 提供独立沙箱与虚拟时钟：`as_of_date` 驱动时间压缩；`EngineProfile × ModelProfile` 做单变量消融（`naive_rag` / `v2_no_gov` / `v3_full`）；支持离线 `DeterministicEmbedder`、脚本化 Mock LLM 与真实 OpenAI 兼容模型；4 层反向审计器把报告指标回溯到 Git diff 与脱敏 LLM 载荷；附带 LongMemEval-S 适配器。

---

## 3. 主流记忆引擎实现原理摘要

### 3.1 Mem0 / Mem0^g（记忆层）

- **核心抽象**：从消息对中抽取的“记忆事实”记录，带 metadata、embedding 与可选实体关系；按 `user_id` / `agent_id` / `run_id` 作用域隔离。
- **写入**：两阶段——**Extraction**（结合会话摘要 + 最近消息 + 新消息对，由 LLM 抽取显著事实）与 **Update**（检索 top-s 相似记忆，论文版通过 tool call 让 LLM 选择 `ADD` / `UPDATE` / `DELETE` / `NOOP`；当前文档说明自动抽取路径偏增量追加，也提供显式 `update`/`delete`）。
- **Mem0^g**：在向量记忆之上增加有向标签图，实体为节点（类型 + embedding + 时间戳），关系为边（`(v_s, r, v_d)` 三元组）。
- **检索**：语义向量、关键词、实体、时间信号融合；OSS 依赖所配置向量库与可选 reranker，Platform 由托管服务融合（实体信号由内置 Graph Memory 提供）。
- **存储**：SQL（事实与 metadata 真相源）+ 向量库 + 实体存储/图存储。
- **特点**：通用、多租户、在线写入、事实级去重与更新；不保存原始对话作为一等公民（`infer=False` 才原样存储）。

### 3.2 Zep / Graphiti（时态知识图谱）

- **核心抽象**：Episode（message / text / JSON）→ 实体节点 + 语义事实边 + 情节边；边带事实内容、来源 episode 与双时序。
- **双时序**：时间轴 T 记录现实世界事实生效/失效（`valid_at` / `invalid_at`），时间轴 T' 记录系统摄入事务时间；支持按时间点/时间区间查询事实。
- **写入**：摄入 Episode 时由 LLM 抽取实体与事实、做实体解析并写入图；Graphiti 支持增量更新与社区/分层结构。
- **检索**：余弦语义搜索 + Okapi BM25 全文搜索 + 图 BFS，再做重排序（RRF/MMR/cross-encoder 等）。
- **存储**：图数据库（如 Neo4j / FalkorDB，Zep 后续推出自研图服务 Konig）。
- **特点**：强在事实级时态推理、关系路径与“某事实何时为真”；需要图数据库与较重的图构建/维护。

### 3.3 Letta / MemGPT（Agent Runtime 原生记忆）

- **核心抽象**：OS 式记忆层级——**Main Context**（系统指令 + 工作上下文/核心记忆块 + FIFO 消息缓冲）与 **External Context**（Recall Storage 全量消息历史 + Archival Storage 任意归档知识）。
- **记忆块（Memory Blocks）**：结构化上下文段，永久可见、无需检索，直接以 XML 风格拼进 prompt；Agent 通过记忆工具自编辑。
- **写入/更新**：由 Agent 在对话中调用记忆编辑工具，或由独立的 **Sleep-time Agent** 在空闲时修改主 Agent 的记忆块与自身上下文（Sleep-time Compute）。
- **检索**：核心记忆常驻上下文；Recall/Archival 通过搜索按需取回。
- **存储**：Letta 服务端/数据库管理 Agent 状态与记忆块历史。
- **特点**：记忆与 Agent 推理循环深度耦合，适合“有状态 Agent”；不是跨 Harness 的独立个人知识库，文件可移植性较弱。

### 3.4 Cognee（ECL 知识图谱管道）

- **核心抽象**：数据集（dataset）+ 文档分块 + 实体/关系 + 摘要 + 权限元数据；三存储（向量库、图库、关系库）。
- **写入**：`cognify` 六阶段管道——文档分类、权限检查、分块、LLM 实体与关系抽取、生成摘要、嵌入向量库并把边提交到图库；重跑只处理新增/变更文件。`memify` 在摄入后精炼图谱。
- **检索**：向量 + 图遍历 + 关系元数据；提供 `remember` / `recall` / `improve` / `forget` 四动词记忆 API（不同版本表述略有差异）。
- **特点**：企业文档/多源知识图谱路线，强调权限、数据集与图谱精炼；需要 LLM + 图数据库 + 向量库组合。

### 3.5 A-MEM（Zettelkasten 式 Agent 记忆，研究）

- **核心抽象**：结构化记忆笔记（上下文描述、关键词、标签、embedding 等属性）。
- **写入**：Note Construction → Link Generation（检索 top-k 相似历史笔记，由 LLM 判断是否建立链接）→ Memory Evolution（新笔记可触发对旧笔记上下文表示与属性的更新）。
- **检索**：查询 embedding 匹配，并沿链接/“box”访问关联记忆。
- **特点**：动态链接与记忆演化思想与 DreamWiki 的卡片关系/`supersedes` 有相通之处，但 A-MEM 是 LLM 自动建链、笔记级粒度，不强调人类可读真相源、治理与部署工程。

### 3.6 MemoryOS（分层记忆 OS，研究）

- **核心抽象**：短时记忆、中时记忆、长期个人记忆（LPM，含用户画像/知识库/特质）三级存储单元。
- **更新**：短→中按对话链 FIFO；中→长采用分段页式组织；长期侧维护静态画像与持续抽取的知识/特质。
- **检索/生成**：分层检索与响应生成模块协同。
- **特点**：把操作系统存储管理思想映射到对话记忆，强调容量、分层与动态更新；偏研究基准（LoCoMo）验证，不是跨工具个人记忆产品。

### 3.7 MemOS（记忆操作系统，研究）

- **核心抽象**：**MemCube**——封装记忆内容与来源、版本等元数据的基本单元，可组合、迁移、融合。
- **记忆类型**：明文记忆（plaintext）、激活记忆（activation-based）、参数记忆（parameter-level），试图统一外部检索与参数化学习。
- **调度**：MemScheduler 按用户/任务/组织上下文动态选择记忆类型，支持 LRU、语义相似度、标签匹配等策略；强调生命周期、可塑性与可演化性。
- **特点**：面向“记忆作为系统资源”的宏大架构，概念完整但工程落地复杂度高；DreamWiki 的 Git+索引+异步整合更偏轻量个人实践。

### 3.8 Supermemory（时态向量-图引擎）

- **核心抽象**：分块摄入 + **contextual memories（原子事实）**，解析块内歧义引用；事实之间定义语义关系（更新/状态变更、扩展、派生），形成版本链。
- **存储/检索**：自研“时态向量-图引擎”，融合向量、FTS 与图；每个用户维护 profile。
- **特点**：强调事实演化、版本历史与陈旧事实遗忘；偏商业 API/托管服务，多租户产品记忆场景。

### 3.9 OpenViking（上下文数据库 / 虚拟文件系统）

- **核心抽象**：把资源、记忆、技能、规则统一为 URI 寻址的虚拟文件系统；检索可以沿目录/链接行走，而不只是查询扁平索引。
- **渐进式披露 L0/L1/L2**：L0 摘要（约 256 字符，用于向量检索与快速筛选）、L1 概览（约 4000 字符，用于重排/导航/选择 L2）、L2 全文（按需深读）。
- **存储**：内容存储（RAGFS/AGFS）与向量索引双层分离，文件 API 读原文，检索接口返回索引摘要。
- **特点**：与 DreamWiki 的 L0/L1/L2 分层和渐进披露最接近；但 OpenViking 是虚拟文件系统 + 专用服务栈，DreamWiki 则以 Git Markdown 为唯一真相源，并额外加入睡眠整合、认知衰减与跨 Harness Hook。

### 3.10 Basic Memory（本地 Markdown + MCP）

- **核心抽象**：用户自选目录下的纯 Markdown 笔记（默认 `~/basic-memory`），本地 SQLite 索引；人类与 LLM 双向读写。
- **检索**：混合全文 + 向量搜索；通过 Markdown 链接形成可遍历图。
- **集成**：MCP server，Obsidian/VS Code 可直接编辑；无需独立服务器。
- **特点**：与 DreamWiki 的“文件优先 + MCP + 本地”最接近，但缺少：异步 LLM 睡眠整合、段落级 PPR、trust/volatility 衰减、Quarantine/注入治理、Push Hook 预注入与跨 Harness 适配层。

### 3.11 LangMem / LangGraph（框架级记忆抽象）

- **记忆分类**：语义记忆（事实/知识/偏好）、情景记忆（经历）、程序性记忆（如何做事/规则/SOP）。
- **实现**：LangGraph 提供命名空间化的长期存储（store）与线程 checkpoint；LangMem SDK 提供语义记忆抽取/搜索与程序性记忆的 prompt 优化；官方明确情景记忆不提供强观点工具，需自行实现模式。
- **特点**：作为应用框架的一部分，由开发者定义记忆语义与存储后端；不提供开箱即用的个人记忆治理、离线整合或跨 Harness 注入。

### 3.12 Memobase（用户画像记忆）

- **核心抽象**：用户 profile 由多条 memo 组成，按 `(topic, subtopic)` 归类；另有 Event Memory 记录用户经历。
- **写入/检索**：从对话中持续抽取/更新用户属性与事件，按画像/事件检索。
- **特点**：面向“理解用户是谁”的画像型记忆，偏结构化属性与事件；不强调通用知识卡片图谱与离线审计。

### 3.13 Claude Code Auto Memory / CLAUDE.md（编码 Agent 内置记忆）

- **CLAUDE.md**：用户手写的持久项目指令，会话启动加载，位于项目根目录，压缩后仍会重新读取。
- **Auto Memory**：Agent 自动写入 `~/.claude/projects/<project>/memory/`；`MEMORY.md` 作为索引（会话启动加载前 200 行或 25 KB，超出会提醒精简），详细内容拆到主题文件；记忆文件带 `type` frontmatter。
- **特点**：项目级、单 Harness、文件化、低门槛；缺少跨项目/跨 Harness 统一大脑、语义多跳检索、异步冲突整合与认知衰减治理。

### 3.14 HippoRAG（PPR 多跳检索算法参照）

- **核心抽象**：用 LLM 从语料抽取 OpenIE 三元组构建无模式知识图谱，作为“人工海马索引”。
- **检索**：识别查询关键概念作为种子节点，在图上运行 Personalized PageRank，一步完成多跳关联召回（HippoRAG 2 进一步加入同义边与更完整的图构建）。
- **与 DreamWiki 的关系**：DreamWiki 的 PPR 思路同源，但图不是实体级开放 KG，而是**卡片级 7 谓词微本体图**，种子来自混合检索的 Top-4 卡片，规模小、可在纯 `numpy` 上毫秒级运行。

---

## 4. 核心维度对比总表

### 4.1 存储与数据模型

| 维度 | DreamWiki | Mem0 / Mem0^g | Zep / Graphiti | Letta / MemGPT | Cognee | Supermemory | OpenViking | Basic Memory |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **定位** | 单用户本地优先个人记忆中枢（编码 Agent） | 通用多租户记忆层/平台 | 时态知识图谱记忆 | 有状态 Agent Runtime | 企业知识图谱 ECL 管道 | 时态向量-图记忆 API | Agent 上下文数据库/虚拟文件系统 | 本地 Markdown + MCP 记忆 |
| **真相源** | 私有 Git 仓库 Markdown | SQL + 向量库（+ 图/实体存储） | 图数据库（+ Episode 存储） | Agent 状态库/服务端 | 向量库 + 图库 + 关系库 | 自研时态向量-图引擎 | RAGFS 内容存储 + 向量索引 | Markdown 文件 + 本地 SQLite 索引 |
| **记忆单元** | L1 主题卡片（含 H2 段落）+ L2 摘要 + L3 原始轮次 | 抽取的事实记录；Mem0^g 为实体/关系三元组 | Episode、实体节点、事实边、社区 | 上下文内 memory blocks；外部 recall/archival 条目 | 文档分块、实体、关系、摘要 | 分块 + 原子事实 + 关系版本链 | 文件/目录项，L0 摘要 / L1 概览 / L2 全文 | Markdown 笔记 + 链接 |
| **图谱形态** | 卡片级 7 谓词有向图（人工+LLM 维护） | 可选实体有向标签图 | 双时序实体-事实知识图谱 | 无显式图；块与归档条目 | 实体-关系图（可对齐本体） | 事实关系图 + 版本链 | 目录/链接层级 + 语义索引 | 通过 Markdown 链接形成图 |
| **时态字段** | `valid_from`、`updated`、`verified_at`、`superseded_by` | 时间元数据（创建/更新时间） | 双时序 `valid_at`/`invalid_at` + 事务时间 | 块历史/检查点（非事实有效期） | 文档/管道元数据 | 事实版本与状态变更 | 文件元数据/会话提交 | 文件时间戳/链接 |
| **多租户** | 否（单用户，多 `scope`） | 是（user/agent/run 等） | 是（多租户/多图） | 是（多 Agent/用户） | 是（数据集 + 权限） | 是（用户 profile） | 面向 Agent/多项目 | 否（本地单用户） |

### 4.2 写入、更新与检索机制

| 维度 | DreamWiki | Mem0 | Zep / Graphiti | Letta / MemGPT | Cognee | Supermemory | OpenViking | Basic Memory |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **写入触发** | Hook 采集 → inbox；Dream 异步批处理 | 应用调用 `add` 在线抽取 | Episode 摄入管线 | Agent 工具调用 / Sleep-time Agent | `cognify` / `memify` 管道 | API 摄入 + 学习模型抽取 | 文件写入/会话提交 | 人或 LLM 直接写 Markdown |
| **LLM 使用位置** | 仅离线 Dream（Triage + Consolidate）；在线召回不调 LLM | 在线抽取 + 更新决策 | 在线/摄入时实体与事实抽取 | 对话中自编辑或睡眠代理 | 摄入时实体/关系/摘要抽取 | 摄入时原子事实抽取与关系判定 | 写入时分摘要/概览 | 无内置 LLM 整合（由外部 Agent 决定） |
| **更新/冲突** | 检索冲突候选 + `supersedes` 关系 + `superseded_by`；保留旧卡与 Git 历史；反回声室 | 论文版 `ADD/UPDATE/DELETE/NOOP`；当前自动路径偏增量，显式 update/delete | 新事实使旧边 `invalid_at`，保留双时序 | 直接改写记忆块；块历史可回退 | 重新 cognify/memify 更新图 | 事实状态变更 + 版本链 + 陈旧遗忘 | 覆盖/版本化文件 | 人工编辑覆盖 |
| **检索信号** | 双语 FTS5 + 段落向量 + RRF + 7 谓词 PPR + 新鲜度衰减 | 语义/关键词/实体/时间（Platform 融合） | 余弦 + BM25 + 图 BFS + 重排序 | 核心块常驻 + recall/archival 搜索 | 向量 + 图遍历 + 关系过滤 | 向量 + FTS + 图 + 时态 | L0 向量筛选 → L1 重排/导航 → L2 深读 | 全文 + 向量 + 链接遍历 |
| **多跳能力** | 2 跳 PPR（卡片级、可解释路径） | Mem0^g 图上关系路径 | 图遍历/事实路径强 | 依赖 Agent 多次搜索 | 图遍历 | 图关系路径 | 目录/链接行走 + 渐进加载 | 链接跟随（需 Agent 主动） |
| **热路径开销** | 纯 CPU 约 6–20 ms；PPR 约 0.3–1.3 ms | 取决于向量库与 reranker；抽取在写入时 | 图库查询 + 重排序；摄入较重 | 核心块占上下文 token；搜索按需 | 检索依赖向量/图库 | 托管服务延迟 | 服务栈延迟 | 本地 SQLite，轻量 |
| **原始证据** | L3 原始轮次实时/归档保留（可配置不进 Git） | 默认不保留原文（可 `infer=False`） | Episode 作为非丢失来源保留 | 消息历史/归档 | 原始文档/分块 | 分块与来源 | 原文文件 | Markdown 原文 |

### 4.3 治理、集成、部署与评测

| 维度 | DreamWiki | Mem0 | Zep / Graphiti | Letta / MemGPT | Cognee | Supermemory | OpenViking | Basic Memory |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **信任/新鲜度治理** | T1/T2/T3 + V0/V1/V2 + 平滑衰减 + JIT 核验 | 元数据/时间信号；无统一信任衰减模型 | 事实有效期双时序 | 无显式衰减；靠块更新 | 权限/数据集；无认知衰减 | 版本链/陈旧遗忘 | 版本/目录管理 | 无 |
| **Prompt Injection / 隔离** | Quarantine + 注入启发式 + SSRF + 密钥脱敏 + 4 门禁 | 文档强调不要存密钥；无统一 Quarantine | 未强调 | 权限/工具控制 | 权限检查 | 平台安全能力（未强调注入隔离） | 权限/边界 | 本地文件权限 |
| **Agent 集成** | Push Hooks（L0/召回/采集）+ MCP 11 工具 | SDK/API；应用自行拼 prompt | SDK/API + 框架集成 | Agent Runtime 内建 | SDK/API + 管道 | API/SDK | MCP/虚拟 FS/服务 | MCP |
| **跨 Harness** | 是（AGY / Pi / Codex / 任意 MCP） | 取决于应用接入 | 取决于应用接入 | 绑定 Letta Runtime | 取决于应用接入 | 取决于应用接入 | 面向多 Agent | MCP 客户端 |
| **部署形态** | 单 Docker 容器 + 薄客户端；可选 GPU/CPU 嵌入故障转移 | 库/SDK + 向量库；或托管 Platform | 服务 + 图数据库 | Agent 服务端 | 管道 + 三存储 | 托管服务/自部署 | 虚拟 FS 服务栈 | 本地 MCP 进程 |
| **可审计/可移植** | 极强：Git diff/revert、纯文本、索引可重建 | 中：数据库记录，导出依赖工具 | 中：图库内容，图查询可审计 | 中：块历史/状态 | 中：图/向量库 + 管道状态 | 中：版本链在平台内 | 较强：文件 + 索引分离 | 强：Markdown 文件 |
| **评测方式** | 自建因果评测（虚拟时钟/消融/反向审计/LongMemEval-S） | LoCoMo、LongMemEval 等公开基准 | LoCoMo、LongMemEval、DMR 等 | 公开基准/自建 | 公开基准/自建 | 公开基准/自研 | 自建场景 | 无统一基准 |

### 4.4 其他相关项目补充

| 项目 | 记忆抽象 | 写入/更新 | 检索 | 与 DreamWiki 的关键差异 |
| :--- | :--- | :--- | :--- | :--- |
| **A-MEM** | 结构化笔记（描述/关键词/标签） | LLM 自动建链 + 记忆演化 | 向量 + 链接/box | 自动建链、笔记级；无 Git 真相源、无治理/衰减、无编码 Agent 集成 |
| **MemoryOS** | 短/中/长期三级记忆 + 画像 | 对话链 FIFO + 分段页式更新 | 分层检索 | OS 式分页与画像；偏研究，非跨工具个人知识库 |
| **MemOS** | MemCube（明文/激活/参数记忆） | 调度、生命周期、融合/迁移 | 按策略调度 | 统一记忆资源与参数记忆；工程栈重，DreamWiki 更轻量 |
| **LangMem / LangGraph** | 语义/情景/程序性记忆 + 命名空间 store | 应用定义抽取/更新 | 语义搜索 + store 查询 | 框架级抽象，不内置治理/离线整合/跨 Harness 注入 |
| **Memobase** | Profile memo（topic/subtopic）+ Event | 持续抽取用户属性/事件 | 画像/事件检索 | 面向用户画像；无通用卡片图谱与知识治理 |
| **Claude Code Auto Memory** | `MEMORY.md` 索引 + 主题文件 + `CLAUDE.md` | Agent 自动写入/人工编辑 | 索引加载 + 文件读取 | 项目级、单 Harness；无跨项目统一大脑、PPR、衰减与 Quarantine |
| **HippoRAG** | OpenIE 三元组实体 KG | LLM 抽取建图 | 查询概念种子 + PPR 多跳 | 实体级开放图 + PPR；DreamWiki 是卡片级微本体 + PPR，轻量可解释 |

---

## 5. 关键差异深度分析

### 5.1 真相源哲学：Git Markdown vs. 数据库优先

- **DreamWiki**：`personal-memory` Git 仓库是唯一真相源；卡片是带 YAML frontmatter 的纯 Markdown，可在 Obsidian/任意编辑器修改，变更通过 `git diff` 审计、`git revert` 回滚；SQLite FTS、`float16` 向量、numpy PPR 图全部是可丢弃缓存，删除后 1–2 秒重建。
- **Mem0 / Zep / Cognee / Supermemory**：数据库是真相源（SQL/向量库/图库/关系库），Markdown 导出不是核心设计；检索依赖数据库索引与 embedding，迁移、审计和人工修改需要额外工具。
- **Basic Memory**：同样以 Markdown 文件为真相源，但索引只是本地 SQLite，不强调 Git 版本审计与“索引完全可丢弃重建”的强约束。
- **Claude Code Auto Memory**：文件化且可读，但作用域是单个项目目录，且 `MEMORY.md` 有明确的行数/字节截断限制。

**影响**：DreamWiki 在**可审计、可移植、防厂商锁定、人类可纠错**上占优；数据库优先方案在**大规模并发、复杂图查询、多租户隔离**上更成熟。

### 5.2 写入路径：异步睡眠整合 vs. 在线抽取

- **DreamWiki**：热路径只做脱敏采集（`/ingest` → inbox），同时把原始轮次立即索引为 `raw_pending` L3；真正的 LLM 抽取/合并放到夜间或周末的 Dream Worker，且分为 Triage（轻量筛选）与 Consolidate（深度整合）两次调用。热路径**不调用 LLM**，不会给每次对话增加秒级延迟。
- **Mem0**：`add` 时在线抽取事实并检索相似记忆做更新决策；写入质量高但依赖同步 LLM 调用，延迟与成本随消息量增长。
- **Zep / Cognee / Supermemory**：在摄入管道中调用 LLM 做实体/关系/事实抽取，属于“写入时计算”，管道较重。
- **Letta**：主 Agent 可在线自编辑记忆块，或用独立 Sleep-time Agent 离线整理；与 DreamWiki 的睡眠整合思想相近，但 Letta 的记忆块是 Agent 上下文的一部分，不是独立 Git 知识库。

**影响**：DreamWiki 适合**高频、碎片化、低延迟**的编码对话；代价是整合有延迟（依赖调度），且整合质量取决于 Dream 模型与批次预算。

### 5.3 记忆粒度：主题卡片 + 段落 vs. 原子事实 / 三元组 / 记忆块

- **DreamWiki**：一张卡片是一个可读主题（如某个项目、概念、决策），内部按 `##` 分节；检索时用**段落级向量 + 最佳段落摘录**，既保留卡片级全局上下文，又避免整篇向量稀释子主题。
- **Mem0 / Supermemory / A-MEM**：偏**原子事实/笔记**，粒度细、去重和更新灵活，但事实之间缺少“人类可读的主题叙事”，且事实抽取可能丢失原始语境。
- **Zep / Mem0^g / HippoRAG**：实体-关系三元组，适合关系推理与多跳问答，但实体解析/消歧和图维护成本高，对个人软性偏好、审美、未成形想法的表达不自然。
- **Letta**：记忆块是**上下文内常驻文本**，适合身份/偏好等必须始终可见的信息；容量受上下文窗口限制，大量知识需外部检索。
- **DreamWiki**：L1 卡片 + L2 摘要 + L3 原文形成“**结论 / 摘要 / 证据**”三层粒度，且 L1 卡片保留人工编辑与叙事性。

**影响**：DreamWiki 的卡片粒度更适合个人心智模型与项目构想；原子事实方案在精确事实更新上更细，但可读性与人工纠错性较弱。

### 5.4 图谱构建：受控微本体 vs. LLM 开放知识图谱

- **DreamWiki**：图是**卡片级**的，边由人工或 Dream LLM 从 7 个固定谓词中选择，权重建模显式且稳定；PPR 直接在 `numpy` 邻接矩阵上迭代，不需要图数据库，路径可解释（`graph_trace` 返回种子、热度、活跃边）。
- **Zep / Cognee / Mem0^g / HippoRAG**：由 LLM 从文本中抽取实体和关系，形成**实体级开放 KG**；表达力强、可做复杂关系推理，但需要实体消歧、schema/本体维护、图数据库与更重的构建管线。
- **A-MEM**：笔记间动态建链，接近“卡片级图”，但链接由 LLM 自动判断，缺少 DreamWiki 的固定谓词语义、人工可编辑真相源与 Git 审计。

**影响**：DreamWiki 用**语义精度换表达力**：图规模小、构建可控、延迟低、易解释；但无法回答“某个人/公司/事件实体之间的细粒度关系”类问题，多跳也主要限制在卡片级 2 跳。

### 5.5 检索：轻量混合 + PPR vs. 向量/图数据库 + 重排序

| 方案 | 在线检索组成 | 延迟/成本特征 |
| :--- | :--- | :--- |
| **DreamWiki** | 双语 FTS5 + H2 段落向量（校准 + RRF）+ 7 谓词 numpy PPR + 新鲜度衰减 + L3 兜底 | 纯 CPU 约 6–20 ms；无 cross-encoder、无在线 LLM query expansion |
| **Mem0** | 向量 + 关键词/实体/时间融合 + 可选 reranker | 取决于向量库/托管服务；Platform 融合更多信号 |
| **Zep / Graphiti** | 余弦 + BM25 + 图 BFS + 重排序 | 图库查询 + 重排序，能力更强但栈更重 |
| **Cognee** | 向量 + 图遍历 + 关系/权限过滤 | 依赖三存储 |
| **Supermemory** | 向量 + FTS + 图 + 时态 | 托管引擎 |
| **OpenViking** | L0 向量筛选 → L1 重排/导航 → L2 深读 | 渐进加载降低上下文成本，但需虚拟 FS 服务 |
| **Basic Memory** | 全文 + 向量 + 链接遍历 | 本地 SQLite，轻量 |
| **Letta** | 核心块常驻 + recall/archival 搜索 | 上下文 token 成本 + 按需检索 |
| **HippoRAG** | 实体 KG 上查询种子 PPR | 多跳强，但需预先建实体图 |

**关键差异**：DreamWiki 把 PPR 用在**卡片关系图**而非实体 KG 上，且种子来自混合检索 Top-4；这是一种“**低成本近似 HippoRAG**”的工程折中。它没有 cross-encoder 重排，也不在热路径调用 LLM，因此延迟极低，但检索上限受 embedding 校准、卡片关系质量和人工谓词权重影响。

### 5.6 时间与认知治理：trust×volatility+JIT vs. 双时序 vs. 版本链

- **DreamWiki**：解决的是“**个人记忆的可信度与陈旧风险**”。`trust` 区分用户确认/对话自述/外部未核实；`volatility` 区分永恒原则/演进项目/易变外部观测；只让 V2 平滑衰减（带 0.75 下限），V0/V1 永不衰减；召回时对陈旧 V2/T1 附加 JIT 核验提示；`verified_at` 仅在实质性第一方更新时自动刷新，防止“美化式编辑洗时间戳”。
- **Zep / Graphiti**：解决的是“**事实在现实世界中的有效期**”。每条事实边有 `valid_at` / `invalid_at` 与事务时间，可查询“某时间点哪些事实为真”；适合事件、关系变化与审计，但不直接表达“这条笔记是否值得信任/是否该衰减”。
- **Supermemory**：用关系版本链（更新/扩展/派生）追踪事实演化与陈旧遗忘，偏产品化事实记忆。
- **Mem0**：主要依靠时间元数据、显式 `update`/`delete` 与检索时的 temporal 信号；没有统一的 trust/volatility 衰减模型。
- **MemoryOS / MemOS**：分层/生命周期调度，但更多是容量与记忆类型管理，不是认知可信度治理。

**影响**：DreamWiki 的模型更贴合**个人长期笔记**（偏好、原则、踩坑、外部观测混杂），能避免“休假一个月后失忆”和“过时外部结论被当铁律”；但它不是完整的事件时间推理系统，无法像 Zep 那样精确回答“去年三月这个关系是否成立”。

### 5.7 触发方式：Push 隐式注入 vs. Pull 工具调用

- **DreamWiki**：双通道。Push：`SessionStart` 注入 L0 世界观；`PreInvocation` / `UserPromptSubmit` / `before_agent_start` 在推理前自动召回 Top-K 软线索；`Stop` 异步采集。Pull：11 个 MCP 工具支持深读、L3 原文、图遍历、写入、Quarantine、Dream 触发等。
- **Mem0 / Zep / Cognee / Supermemory**：以 API/SDK Pull 为主，应用需要在每次模型调用前显式 `search` 并拼入 prompt；记忆系统本身不知道当前 harness 的用户提示。
- **Letta**：Runtime 内建，核心记忆块自动进入上下文（类似 Push），但绑定 Letta 的 Agent 循环。
- **Basic Memory**：MCP Pull，由 Agent 主动调用工具读写。
- **Claude Code Auto Memory**：会话启动自动加载 `MEMORY.md` 索引（Push），但仅限 Claude Code 单 Harness、项目级。

**影响**：DreamWiki 的 Push 通道直接解决“**模型不知道自己知道**”的问题，让用户随口问概念时也能触发个人语境联想；代价是必须维护多 Harness 适配器，并用去重/短超时/静默降级控制侵入性。

### 5.8 人机协作与可审计性

- **DreamWiki**：人类可直接在 Obsidian/Git 中改卡片，`git diff` 审阅每次 Dream 变更，`git revert` 回滚整次整合；Quarantine 把高风险变更挡在人工审阅前；L0 `index.md` 通过 4 门禁实现“安全追加自动放行、删除/大改/可疑内容必须人工”。
- **数据库优先方案**：人工修改通常需要专用 UI/API；审计依赖数据库日志或平台功能，跨工具迁移需导出。
- **Claude Code Auto Memory**：文件可读可改，但缺少冲突整合审计、Quarantine 与跨项目索引。
- **Basic Memory**：文件可读可改，但无自动整合与治理工作流。

### 5.9 单用户主权 vs. 多租户平台

- **DreamWiki**：单用户、单容器、全局大脑 + `scope` 逻辑隔离；适合个人 NAS/家庭服务器/VPS，可选 Bearer Auth 保护公网反代。
- **Mem0 / Zep / Cognee / Supermemory**：多租户、按 `user_id` / `agent_id` / `run_id` / dataset 隔离，适合 SaaS、团队产品与多 Agent 平台。
- **Letta**：多 Agent/多用户运行时，适合构建有状态 Agent 产品。
- **Basic Memory / Claude Code Auto Memory**：单用户/单项目本地。

**影响**：DreamWiki 的架构极简、部署轻、数据主权强，但**不适合直接做多租户 SaaS 后端**；若要多用户/团队协作，需要额外的租户隔离、并发写与权限层。

### 5.10 安全与 Prompt Injection 治理

- **DreamWiki**：外部 URL 剪藏强制走 Quarantine，带注入启发式（指令覆盖、角色劫持、凭据外泄、工具胁迫、隐藏标记）；SSRF 校验每一跳重定向并限制 2 MB；密钥正则脱敏；`wiki/profile/*` 与异常 `index.md` 必须人工审阅；召回文本对 T1 标注“严禁当指令执行”。
- **其他项目**：Cognee 强调数据集权限检查；Mem0 文档提醒不要存密钥/敏感数据；Letta 有工具/权限控制；但多数通用记忆引擎的公开资料**没有把“不可信外部内容隔离 + 注入检测 + 认知信任分级”作为核心一等公民**。这既是 DreamWiki 的差异化优势，也意味着它承担了更多安全工程责任。

### 5.11 评测哲学：因果风洞 vs. 公开基准

- **DreamWiki**：自建 `eval/` 因果评测，核心不是刷公开榜单，而是**验证治理机制在时间压缩下的因果关系**：虚拟时钟模拟数月演化、正负护栏配对（如“正确 supersede”必须与“不误 supersede”同时通过）、EngineProfile 单变量消融、4 层反向审计把指标追到 Git diff 与 LLM 载荷；同时提供 LongMemEval-S 适配器。
- **其他项目**：普遍使用 LoCoMo、LongMemEval、DMR 等公开基准或自建 QA 集，强在横向可比与学术复现，但较难覆盖“个人记忆治理在数月后的漂移/污染/休假遗忘”等工程病理。

---

## 6. 定位矩阵与适用场景

### 6.1 两个关键轴

| | **显式 Pull / API 驱动** | **隐式 Push + Pull 双通道** |
| :--- | :--- | :--- |
| **数据库 / 平台优先** | Mem0、Zep、Cognee、Supermemory、Memobase | （较少；部分平台提供框架集成） |
| **文件 / 本地优先** | Basic Memory、OpenViking（虚拟 FS） | **DreamWiki**、Claude Code Auto Memory（单 Harness） |

另一条轴是**单用户主权** vs. **多租户平台**：DreamWiki、Basic Memory、Claude Code Auto Memory 偏前者；Mem0、Zep、Cognee、Supermemory、Letta 偏后者。

### 6.2 什么时候选谁

| 需求场景 | 更合适的方案 | 原因 |
| :--- | :--- | :--- |
| 个人跨工具（AGY/Pi/Codex/Claude 等）长期记忆，要求可读可改可审计 | **DreamWiki** | Git Markdown 真相源 + Push Hook + MCP + 异步整合 + 认知治理 |
| 给 SaaS 产品加多用户/多 Agent 长期记忆 | **Mem0 / Supermemory** | 成熟的多租户作用域、在线抽取、托管/可扩展存储 |
| 需要事实级时态推理、关系路径、事件有效期 | **Zep / Graphiti** | 双时序知识图谱 + 图检索 + 重排序 |
| 构建有状态 Agent，需要上下文内可编辑记忆 | **Letta / MemGPT** | Memory blocks + 自编辑工具 + Sleep-time Compute |
| 企业文档/多源数据构建可查询知识图谱 | **Cognee** | ECL 管道 + 向量/图/关系三存储 + 权限/数据集 |
| 本地 Markdown 知识库 + MCP 双向读写，轻量无服务器 | **Basic Memory** | 文件优先 + SQLite 混合检索 + MCP |
| 单项目、单 Harness 的编码记忆 | **Claude Code Auto Memory / CLAUDE.md** | 零配置、项目级、会话启动自动加载 |
| 研究 Zettelkasten 动态链接 / 分层记忆 OS / PPR 多跳算法 | **A-MEM / MemoryOS / MemOS / HippoRAG** | 前沿架构与算法参照 |
| 框架内自定义记忆语义（LangChain 生态） | **LangMem / LangGraph** | 命名空间 store + 语义/程序性记忆工具 |

---

## 7. DreamWiki 的局限与可借鉴方向

### 7.1 当前局限（基于实现原理的客观判断）

1. **图谱是卡片级而非实体级**：无法做细粒度实体关系推理（如“某人—公司—事件”）；PPR 主要 2 跳，权重与谓词由人工设定，非学习得到。
2. **单用户单写者假设**：Git `RLock` 保证进程内串行，但不支持多用户/多写者并发协作与租户隔离。
3. **热路径无重排序**：依赖双语 FTS5 + 段落向量 + 校准/RRF + PPR；在复杂语义查询上可能弱于 cross-encoder/LLM 重排方案。
4. **Dream 质量依赖 LLM**：夜间整合的抽取、冲突判断与 `supersedes` 决策受模型能力影响；虽然有 Quarantine、反回声室与 Git 回滚，但仍需关注整合漂移。
5. **评测以自建场景为主**：虚拟时钟与消融设计很适合治理验证，但公开基准覆盖仍有限（如 LongMemEval-S 30q），横向可比性不如通用记忆平台。
6. **L3 原始层带来隐私与存储成本**：虽支持脱敏、2 MB 限制与 `ARCHIVE_RAW_TO_GIT=false`，但原始对话索引仍需谨慎管理。
7. **不是通用 Agent Runtime**：不提供工具执行、Agent 循环、多 Agent 编排；定位是编码 Agent 的个人记忆中枢。

### 7.2 可借鉴方向

| 来源 | 可借鉴点 | 对 DreamWiki 的潜在价值 |
| :--- | :--- | :--- |
| **Zep / Graphiti** | 事实级 `valid_at`/`invalid_at` 双时序 | 在卡片内部对关键断言记录有效期，而不只做卡片级 `superseded_by` |
| **Mem0 / Supermemory** | 原子事实抽取、关系版本链、状态变更 | 为 Dream 提供更细粒度冲突检测与事实级证据溯源 |
| **A-MEM** | 动态链接生成与记忆演化 | 让 Dream 在写入新卡时自动建议/维护更多跨主题关联（仍保持人工可审） |
| **OpenViking** | URI 虚拟文件系统 + L0/L1/L2 渐进披露 | 为跨项目/多模态资源提供统一寻址与更细的渐进加载 |
| **Cognee** | 本体对齐、权限与数据集管道 | 若扩展团队/多项目场景，可引入显式本体与权限模型 |
| **Letta** | Sleep-time Agent、上下文内记忆块 | 将 L0/核心偏好以更结构化的“常驻块”注入，减少每次检索依赖 |
| **HippoRAG** | 实体级 KG + PPR 多跳 | 在需要强关系推理的场景增加可选实体图索引，与现有卡片图互补 |
| **Basic Memory** | 极简双向文件同步 | 进一步简化客户端与人工编辑体验，降低接入成本 |

---

## 8. 参考资料

### 8.1 当前项目资料

- [README.md](../README.md) / [README.zh-CN.md](../README.zh-CN.md)
- [01 · Design Philosophy](01-design-philosophy.md)
- [02 · Technical Architecture](02-architecture.md)
- [05 · Operations, Tuning & Production Lessons](05-operations-and-tuning.md)
- [06 · Causal Eval Harness](06-causal-eval-harness.md)
- 源码：[`server/indexer.py`](../server/indexer.py)、[`server/dream_worker.py`](../server/dream_worker.py)、[`server/embeddings.py`](../server/embeddings.py)、[`server/quarantine.py`](../server/quarantine.py)、[`server/server.py`](../server/server.py)、[`client/mem_hook.py`](../client/mem_hook.py)

### 8.2 对比项目资料

- **Mem0**：[Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory (arXiv:2504.19413)](https://arxiv.org/html/2504.19413) · [How Mem0 Works](https://docs.mem0.ai/core-concepts/how-it-works)
- **Zep / Graphiti**：[Zep: A Temporal Knowledge Graph Architecture for Agent Memory (arXiv:2501.13956)](https://arxiv.org/html/2501.13956) · [Beyond Static Graphs: Engineering Evolving Relationships](https://www.getzep.com/blog/beyond-static-knowledge-graphs/) · [Why we built a graph database service for agent memory](https://www.getzep.com/blog/why-we-built-a-graph-database-service-for-agent-memory/)
- **Letta / MemGPT**：[MemGPT: Towards LLMs as Operating Systems (arXiv:2310.08560)](https://arxiv.org/pdf/2310.08560v1) · [Memory blocks (core memory)](https://docs.letta.com/guides/core-concepts/memory/memory-blocks) · [Sleep-time Compute](https://www.letta.com/blog/sleep-time-compute/) · [Sleep-time Compute (arXiv:2504.13171)](https://arxiv.org/html/2504.13171v1)
- **Cognee**：[AI Memory Architecture: How cognee Builds AI Memory for Agents](https://www.cognee.ai/how-cognee-builds-ai-memory) · [Data Flows](https://docs.cognee.ai/core-concepts/data-flows) · [AI Agent Memory Architecture](https://www.cognee.ai/ai-agent-memory-architecture)
- **A-MEM**：[A-MEM: Agentic Memory for LLM Agents (arXiv:2502.12110)](https://arxiv.org/abs/2502.12110)
- **MemoryOS**：[Memory OS of AI Agent (EMNLP 2025)](https://aclanthology.org/2025.emnlp-main.1318/)
- **MemOS**：[MemOS: A Memory OS for AI System (arXiv:2507.03724)](https://arxiv.org/html/2507.03724v2)
- **Supermemory**：[Supermemory Research](https://supermemory.ai/research) · [How Supermemory works](https://supermemory.mintlify.dev/docs/concepts/how-it-works)
- **OpenViking**：[架构与存储](https://docs.openviking.ai/zh/concepts/architecture) · [Context Layers (L0/L1/L2)](https://docs.openviking.ai/en/concepts/03-context-layers)
- **Basic Memory**：[Basic Memory 官网](https://www.basicmemory.com/) · [basic-memory (PyPI)](https://pypi.org/project/basic-memory/)
- **LangMem / LangGraph**：[LangMem SDK for agent long-term memory](https://blog.langchain.com/langmem-sdk-launch/) · [LangGraph Memory Overview](https://docs.langchain.com/oss/javascript/langgraph/memory)
- **Memobase**：[Memobase Architecture Overview](https://docs.memobase.io/DOC)
- **Claude Code Auto Memory**：[How Claude remembers your project](https://code.claude.com/docs/en/memory)
- **HippoRAG**：[HippoRAG (NeurIPS 2024)](https://proceedings.nips.cc/paper_files/paper/2024/file/6ddc001d07ca4f319af96a3024f6dbd1-Paper-Conference.pdf) · [From RAG to Memory: HippoRAG 2 (arXiv:2502.14802)](https://arxiv.org/html/2502.14802v1)

---

*文档结束。若后续引入新版本（如 DreamWiki v4.x 或上述项目重大架构变更），建议在对应章节补充版本号与日期，以保持对比结论的可复核性。*
