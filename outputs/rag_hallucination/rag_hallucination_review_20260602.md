# 检索增强生成系统中的幻觉抑制研究综述

> **综述类型**：叙述性综述（Narrative Review）
> **检索日期**：2026-06-02
> **检索范围**：arXiv, Semantic Scholar, ACL Anthology, OpenReview（开放获取文献）
> **时间跨度**：2023–2025

---

## 摘要

检索增强生成（Retrieval-Augmented Generation, RAG）通过引入外部知识库检索来缓解大语言模型（LLMs）的知识局限，但其自身仍面临幻觉问题——模型可能生成与检索内容不一致或与事实相悖的输出。本文对 RAG 系统中幻觉的定义、分类体系、检测方法和缓解策略进行了系统梳理。我们首先梳理了幻觉的知识型与逻辑型二分法，以及从显性冲突到隐性无据信息引入的四分类体系；进而比较了基于自然语言推理、LLM-as-Judge、token级归因等检测范式；最后分析了 Self-RAG、Corrective RAG、归因技术及 Agentic RAG 等缓解路线的设计思路与实证表现。综述以原创热力图和散点图总结了各方法在不同评估维度上的相对优势，并指出当前研究在跨领域泛化、实时检测效率、归因可解释性等方面的不足。

**关键词**：检索增强生成；幻觉；事实一致性；Self-RAG；Corrective RAG；幻觉检测

---

## 1. 引言

大语言模型在文本生成、问答、摘要等任务中展现了卓越能力，但其输出中频繁出现的"幻觉"（hallucination）现象——即生成内容与可验证事实或给定上下文不一致——严重制约了其在医疗、法律、金融等高可靠性场景中的部署。检索增强生成（RAG）[^1] 被广泛视为缓解 LLM 幻觉的关键技术范式：通过在生成前从外部知识库检索相关文档，RAG 为模型提供了可溯源的事实基础。

然而，RAG 本身并不天然消除幻觉。当检索系统返回不相关、过时或矛盾的文档时，模型可能被误导；即使检索质量良好，模型也可能因过度依赖参数化知识而忽视检索内容。因此，**RAG 系统中的幻觉问题**已成为一个独立且活跃的研究子领域。

本文旨在对 RAG 中幻觉的定义、分类、检测与缓解进行系统综述，覆盖 2023–2025 年间的主要工作。综述的主要贡献包括：(1) 整合多源幻觉分类体系；(2) 比较主流检测方法的适用条件与性能边界；(3) 分析代表性缓解框架的技术路线与实证证据；(4) 以原创综述图表总结方法-维度对应关系。

---

## 2. RAG 基础架构与幻觉来源

### 2.1 RAG 的基本流程

标准 RAG 流程包含三个阶段：索引（Indexing）、检索（Retrieval）和生成（Generation）。文档首先被分割为块并编码为向量存入索引库；接收到用户查询后，检索模块从库中召回最相关的 k 个文档块；这些块与原始查询拼接后送入 LLM，由 LLM 基于检索到的上下文生成最终回答。

![原图：RAG 问答流程，摘自 Gao et al. (2024) Fig. 2, p.3, URL/DOI: https://arxiv.org/abs/2312.10997；版权/许可请正式使用前确认](extracted/rag_survey/figures/rag_survey_2312.10997_p003_img01.png)

**图 1. 原图：RAG 在问答中的典型流程。** 来源：Gao et al. (2024), "Retrieval-Augmented Generation for Large Language Models: A Survey", 原始 Fig. 2, p.3, DOI: arXiv:2312.10997。该图展示了索引、检索、生成三个核心步骤。请在正式发布或投稿前确认复用授权。

```mermaid
flowchart TB
    Q[用户查询] --> E[查询编码]
    E --> R[向量检索<br/>Top-k 召回]
    subgraph KB[外部知识库]
        D1[文档块 1]
        D2[文档块 2]
        D3[...]
    end
    R --> KB
    KB --> C[检索上下文拼接]
    Q --> C
    C --> G[LLM 生成]
    G --> A[最终回答]
```

**图 2. 重绘图：根据图 1 改绘的 RAG 核心流程摘要。** 本图简化了原图的索引细节，突出"检索上下文拼接"作为连接外部知识与 LLM 的关键节点，便于综述后续分析幻觉在此节点上的产生机制。

### 2.2 三种 RAG 范式

根据检索与生成之间的交互复杂度，RAG 已从朴素的"检索-阅读"范式演进出三条技术路线：Naive RAG、Advanced RAG 和 Modular RAG [^1]。

![原图：RAG 三种范式对比，摘自 Gao et al. (2024) Fig. 3, p.4, URL/DOI: https://arxiv.org/abs/2312.10997；版权/许可请正式使用前确认](extracted/rag_survey/figures/rag_survey_2312.10997_p004_img01.png)

**图 3. 原图：RAG 三种范式对比。** 来源：Gao et al. (2024), 原始 Fig. 3, p.4。分别为 Naive RAG（索引-检索-生成线性流程）、Advanced RAG（引入预检索和后检索优化）、Modular RAG（功能模块自由组合）。正式发布或投稿前请确认复用授权。

```mermaid
flowchart LR
    subgraph Naive["Naive RAG"]
        N1[索引] --> N2[检索] --> N3[生成]
    end
    subgraph Advanced["Advanced RAG"]
        A1[索引优化] --> A2[查询改写] --> A3[检索] --> A4[重排序] --> A5[生成]
    end
    subgraph Modular["Modular RAG"]
        M1[检索模块] <--> M2[记忆模块]
        M2 --> M3[生成模块]
        M3 --> M4[反思模块]
        M4 -.-> M1
    end
```

**图 4. 重绘图：根据图 3 改绘的三种 RAG 范式对比。** 本重绘图简化了原图中的具体方法名，改用通用节点概括各范式的核心差异，以便综述读者快速把握架构演进主线。

### 2.3 RAG 中幻觉的产生来源

幻觉在 RAG 管道中的产生可从以下环节追溯：

1. **检索失败**：查询-文档语义不匹配导致召回不相关文档，LLM 被迫依赖参数化知识生成。
2. **上下文冲突**：多个检索文档间存在矛盾信息，LLM 缺乏一致性判断能力。
3. **知识优先偏差**：LLM 内部参数化知识过强时，模型倾向于忽略检索上下文（Prior-Knowledge Override）[^2]。
4. **归因失败**：LLM 的 Feed-Forward Networks（FFNs）在深层过度注入参数化知识，而 Attention Heads 未能充分关注检索上下文中的关键 tokens [^3]。

---

## 3. 幻觉分类体系

### 3.1 知识型与逻辑型二分法

Li et al. (2025) 提出的应用导向综述将幻觉分为两大类 [^4]：**知识型幻觉**（Knowledge-based Hallucination）源于知识缺失或过时——即 LLM 缺乏回答所需的事实信息；**逻辑型幻觉**（Logic-based Hallucination）则源于推理链断裂或逻辑不一致，即使模型拥有正确的知识也可能发生。该二分法直接对应不同的缓解策略：知识型幻觉适合通过改进检索和知识图谱增强来解决，而逻辑型幻觉则需要 Chain-of-Thought（CoT）推理增强或符号推理框架。

![原图：两种幻觉类型，摘自 Li et al. (2025) Fig. 1, p.2, URL/DOI: https://arxiv.org/abs/2510.24476；版权/许可请正式使用前确认](extracted/hallucination_survey/pages/hallucination_survey_2510.24476_p002.png)

**图 5. 原图：LLM 响应中的两种幻觉类型。** 来源：Li et al. (2025), "Mitigating Hallucination in Large Language Models (LLMs): An Application-Oriented Survey on RAG, Reasoning, and Agentic Systems", 原始 Fig. 1, p.2, DOI: arXiv:2510.24476。正式发布或投稿前请确认复用授权。

```mermaid
flowchart TB
    H[幻觉 Hallucination] --> KB[知识型幻觉<br/>Knowledge-based]
    H --> LB[逻辑型幻觉<br/>Logic-based]
    KB --> KB1[知识缺失]
    KB --> KB2[知识过时]
    KB --> KB3[知识冲突]
    LB --> LB1[推理链断裂]
    LB --> LB2[逻辑跳跃]
    LB --> LB3[前提不一致]
    KB1 -.->|缓解| RAG[RAG 检索增强]
    KB2 -.->|缓解| KU[知识更新]
    KB3 -.->|缓解| CR[冲突消解]
    LB1 -.->|缓解| CoT[Chain-of-Thought]
    LB2 -.->|缓解| SR[符号推理]
    LB3 -.->|缓解| SC[自洽性检查]
```

**图 6. 重绘图：根据图 5 改绘的幻觉分类框架。** 本图在二分法基础上明确了各类幻觉的子类型及对应的缓解策略（用虚线箭头标识），以服务综述的综合分析。

### 3.2 RAGTruth 四分类体系

Niu et al. (2024) 在 RAGTruth 语料库中建立了更细致的幻觉标注体系 [^5]，将 RAG 输出中的幻觉分为四类：

- **显性冲突（Evident Conflict）**：输出与检索文档之间存在直接、可明确识别的矛盾（如数字、名称错误）。
- **隐性冲突（Subtle Conflict）**：输出在语义层面上偏离检索文档，可能改变上下文含义但不直接矛盾。
- **显性无据信息引入（Evident Baseless Info）**：编造检索文档中完全不存在的事实。
- **隐性无据信息引入（Subtle Baseless Info）**：基于检索文档进行主观推断或过度概括，引入文档未支持的细节。

RAGTruth 在约 18,000 个 RAG 自然生成回答上进行了词级别的幻觉标注，为检测模型的训练提供了宝贵监督信号。

![原图：RAGTruth 数据构建流程，摘自 Niu et al. (2024) Fig. 1, p.4, URL/DOI: https://arxiv.org/abs/2401.00396；版权/许可请正式使用前确认](extracted/ragtruth/figures/ragtruth_2401.00396_p004_img01.jpeg)

**图 7. 原图：RAGTruth 数据收集流程。** 来源：Niu et al. (2024), "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models", ACL 2024, 原始 Fig. 1, p.4, DOI: arXiv:2401.00396。正式发布或投稿前请确认复用授权。

```mermaid
flowchart LR
    subgraph Data["数据构建流程"]
        A[任务采样<br/>QA/摘要/数据到文本] --> B[LLM 生成<br/>多个模型]
        B --> C[词级标注<br/>人工+模型]
        C --> D[四分类标注]
    end
    subgraph Types["四类幻觉"]
        T1[显性冲突<br/>Evident Conflict]
        T2[隐性冲突<br/>Subtle Conflict]
        T3[显性无据信息<br/>Evident Baseless]
        T4[隐性无据信息<br/>Subtle Baseless]
    end
    D --> T1
    D --> T2
    D --> T3
    D --> T4
```

**图 8. 重绘图：根据图 7 改绘的 RAGTruth 数据流程与四分类体系。** 重绘图将原图的数据收集流程与幻觉类别整合为统一的可视化，突出综述关注的分类维度。

---

## 4. 幻觉检测方法

幻觉检测是在 RAG 输出中识别和定位幻觉内容的关键环节。现有方法可按检测粒度分为**响应级**（是否存在幻觉）和**片段级/词级**（幻觉的具体位置），按技术路线可分为以下几类：

### 4.1 基于自然语言推理（NLI）的方法

NLI 检测将 RAG 输出分解为原子声明（atomic claims），逐一声明与检索上下文进行蕴含关系判断。RAGAS Faithfulness 指标即采用此范式。HHEM（Hughes Hallucination Evaluation Model, Vectara）是一个专用的 NLI 式检测模型，实验表明当检索上下文被提供时其准确率从 27% 跃升至 83%，有力证明了上下文对检测的关键作用。

### 4.2 LLM-as-Judge 方法

使用强 LLM（通常是 GPT-4）作为评判者，通过 Chain-of-Thought 提示让模型判断输出是否包含幻觉。Self-Consistency CoT 通过多次采样投票将准确率提升至 95% 以上，是当前最强的检测基线之一。但其高计算成本和依赖外部 API 的特性限制了实时部署。

### 4.3 Token 级归因与概率方法

ReDeEP [^3] 通过因果分析发现幻觉 tokens 在 LLM 内部的表征特征：**Knowledge FFNs** 在后层过度写入参数化知识，而 **Copying Heads** 对检索上下文的注意力不足。TPA/SPAD (2025) 将每个 token 的概率分解为七个来源（查询、RAG 上下文、历史 tokens、自身 token、FFN、LayerNorm、初始嵌入），通过来源分布异常检测幻觉 [^6]。

### 4.4 检测方法综合比较

![原创综述图表：幻觉检测方法在闭域和开放域数据集上的性能散点图](chart_scatter_detection_performance.png)

**图 9. 综述散点图：幻觉检测方法在闭域（HaluEval 2.0 / RAG 上下文可用）与开放域（TruthfulQA / 无上下文）条件下的性能分布。** 数据综合自 Chen (2024) 的基准测试和 Cleanlab TLM 评估报告 [^7]。散点位于对角线上方表明该方法在闭域中的性能优于开放域——这恰好验证了 RAG 提供的检索上下文对幻觉检测的增益。Self-Consistency CoT 和 TLM 在两个场景下均保持在 0.9 以上的高准确率，而 HHEM 在无上下文时急剧下降，揭示了其对检索上下文的强依赖。

---

## 5. 幻觉缓解策略

### 5.1 Self-RAG：自反思检索增强生成

Self-RAG（Asai et al., 2023）[^8] 是最早系统性处理 RAG 中幻觉问题的框架之一。其核心创新是在生成过程中引入**反思令牌**（Reflection Tokens），包括 `<Retrieve>`（是否需要检索）、`<Relevant>`（检索结果是否相关）、`<Supported>`（生成内容是否被检索支持）、`<Useful>`（信息是否有用）。通过在训练数据中加入这些令牌的监督信号，Self-RAG 让模型同时学习"何时检索""检索什么""如何评估检索质量"和"如何批判自己的生成"。

![原图：Self-RAG 框架概览，摘自 Asai et al. (2023) Fig. 1, p.2, URL/DOI: https://arxiv.org/abs/2310.11511；版权/许可请正式使用前确认](extracted/self_rag/pages/self_rag_2310.11511_p002.png)

**图 10. 原图：Self-RAG 框架概览。** 来源：Asai et al. (2023), "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection", 原始 Fig. 1, p.2, DOI: arXiv:2310.11511。正式发布或投稿前请确认复用授权。

```mermaid
flowchart TB
    Q[输入查询] --> RT{检索触发<br/>&lt;Retrieve&gt;}
    RT -->|需要检索| R[文档检索]
    RT -->|无需检索| G1[直接生成]
    R --> RE{相关性评估<br/>&lt;Relevant&gt;}
    RE -->|相关| G2[基于上下文生成]
    RE -->|不相关| G1
    G2 --> SUP{支撑性检查<br/>&lt;Supported&gt;}
    SUP -->|完全支撑| OUT[输出]
    SUP -->|部分支撑| REF[修正生成]
    SUP -->|无支撑| G1
    REF --> SUP
    G1 --> US{有用性检查<br/>&lt;Useful&gt;}
    US --> OUT
```

**图 11. 重绘图：根据图 10 改绘的 Self-RAG 自反思机制。** 本图将原框架中的四种反思令牌组织为决策树，突出"检索触发-相关性评估-支撑性检查"的递进推理链，便于综述读者从控制流角度理解 Self-RAG 的幻觉防御逻辑。

Self-RAG 在六个任务（包括开放域 QA、事实验证、长文本生成）上的实验表明，其在事实准确性和引用正确性上一致优于标准 RAG 和纯 LLM 基线，尤其在需要精确事实支撑的任务中优势显著。

### 5.2 CRAG：纠正式检索增强生成

CRAG（Corrective RAG）[^9] 的出发点更为务实：**当检索失败时怎么办？** CRAG 设计了一个轻量级检索评估器（基于 T5-large，仅 0.77B 参数），对每次检索返回的文档质量进行评分，并根据置信度触发三种纠正动作：

- **置信度高（Correct）**：对检索文档进行"分解-重组"（decompose-then-recompose），过滤不相关片段。
- **置信度低（Incorrect）**：丢弃检索文档，转而进行大规模网络搜索。
- **模糊（Ambiguous）**：同时使用优化后的检索结果和网络搜索结果。

![原图：CRAG 推理流程概览，摘自 Yan et al. (2024) Fig. 2, p.4, URL/DOI: https://arxiv.org/abs/2401.15884；版权/许可请正式使用前确认](extracted/crag/figures/crag_2401.15884_p004_img02.jpeg)

**图 12. 原图：CRAG 推理流程概览。** 来源：Yan et al. (2024), "Corrective Retrieval Augmented Generation", 原始 Fig. 2, p.4, DOI: arXiv:2401.15884。正式发布或投稿前请确认复用授权。

```mermaid
flowchart TB
    Q[查询] --> RET[检索]
    RET --> EVAL[检索评估器<br/>T5-large, 置信度评分]
    EVAL -->|高置信| CORRECT[分解-重组<br/>过滤不相关片段]
    EVAL -->|低置信| INCORRECT[丢弃检索结果<br/>→ 网络搜索]
    EVAL -->|模糊| AMBIG[合并检索+搜索]
    CORRECT --> GEN[LLM 生成]
    INCORRECT --> GEN
    AMBIG --> GEN
    GEN --> OUT[输出]
```

**图 13. 重绘图：根据图 12 改绘的 CRAG 纠错机制。** 重绘图以决策分支形式呈现三种纠正动作的触发条件，并标注了评估器的参数规模（0.77B），突出 CRAG "轻量级评估 + 分级纠正" 的设计哲学。

CRAG 的 plug-and-play 设计使其可以无缝集成到现有 RAG 系统（包括 Self-RAG），且计算开销仅增加 2-5% FLOPs。在 PopQA、Biography、PubHealth、ARC-Challenge 四个数据集上的评估表明，CRAG 在检索质量波动时保持了比标准 RAG 和 Self-RAG 更稳定的生成质量。

### 5.3 归因技术与上下文忠实度优化

归因（Attribution）技术 [^10] 旨在建立 "生成内容 ↔ 检索文档片段" 的可追溯映射，从而在源头上约束幻觉。核心思路包括：

- **引用生成**：训练模型在生成的同时产出对检索文档的引用标记。
- **似然度位移**（Likelihood Displacement）：通过 DPO 将概率质量从参数化 tokens 转移到上下文对齐 tokens [^11]。
- **Token-Guard** [^12]：在解码阶段对候选 token 进行潜在空间评分，剪枝低置信度 tokens，并通过分段幻觉评分进行迭代修正。

### 5.4 Agentic RAG 与推理增强

最新的趋势是将 RAG 嵌入到 Agent 框架中，结合推理增强进行多轮验证 [^4]。典型 Agentic RAG 流程包括：
1. 分解复杂查询为子问题。
2. 对每个子问题执行检索-生成-验证循环。
3. 当验证失败时触发重检索或知识回溯。
4. 综合子问题答案并验证全局一致性。

Li et al. (2025) 指出，Agentic RAG 结合了 RAG 在知识型幻觉上的优势和推理增强在逻辑型幻觉上的优势，形成了一个覆盖两类幻觉的统一缓解框架 [^4]。

---

## 6. 综合比较与分析

### 6.1 幻觉缓解方法的多维比较

![原创综述图表：幻觉缓解方法在各评估维度上的热力图](chart_heatmap_methods_vs_dimensions.png)

**图 14. 综述热力图：幻觉缓解方法在各评估维度上的近似得分。** 数据综合自 Gao et al. (2024)[^1], Li et al. (2025)[^4], Niu et al. (2024)[^5] 等多篇综述的实验报告和方法分析。得分反映了各方法在相应维度上的相对强度（0.0–1.0），为近似估计而非精确指标。Agentic RAG 在推理正确性和归因两个维度上领先，Self-RAG 和 CRAG 在事实性和鲁棒性上表现均衡，归因技术在忠实度和来源归因上具有专长优势。

**表 1. 代表性幻觉缓解方法对比**

| 方法 | 核心机制 | 检索依赖 | 额外计算 | 知识型幻觉 | 逻辑型幻觉 | 代表论文 |
|------|---------|---------|---------|-----------|-----------|---------|
| Standard RAG | 检索-阅读 | 高 | 低 | 部分缓解 | 不处理 | Lewis et al. (2020) |
| Self-RAG | 反思令牌自批判 | 按需 | 中（训练+推理） | 显著缓解 | 部分缓解 | Asai et al. (2023) |
| CRAG | 检索评估+分级纠正 | 高+网络搜索备选 | 低（+2-5% FLOPs） | 显著缓解 | 不直接处理 | Yan et al. (2024) |
| RAG + CoT | 推理增强 | 中 | 高（推理链tokens） | 部分缓解 | 显著缓解 | Li et al. (2025) |
| RAG + PEFT | 微调检测器辅助 | 高 | 中（微调阶段） | 显著缓解 | 不处理 | THaMES (2024) |
| RAG + Attribution | 片段-输出归因 | 高 | 中 | 显著缓解 | 部分缓解 | TechRxiv (2025) |
| KG-Enhanced RAG | 知识图谱结构化检索 | 中 | 中（KG维护） | 显著缓解 | 部分缓解 | Re-KGR (2024) |
| Agentic RAG | 多轮检索-验证循环 | 动态 | 高 | 显著缓解 | 显著缓解 | Li et al. (2025) |

### 6.2 评估基准与指标体系

![原创综述图表：基于 RAGTruth 语料库的幻觉类型分布](chart_bar_hallucination_types.png)

**图 15. 综述柱状图：RAG 系统中各类型幻觉的相对分布频率。** 数据基于 Niu et al. (2024) [^5] 的 RAGTruth 语料库（约 18,000 个回答）的标注统计。显性冲突（35%）和显性无据信息引入（28%）占总幻觉的大部分，表明当前 RAG 系统的幻觉主要表现为"可以被明确检测到的事实错误"，这对检测方法的设计有重要启示。

常用的 RAG 幻觉评估基准包括：

- **TruthfulQA**：开放域 QA，测试模型不受检索上下文约束时的真实性。
- **HaluEval 2.0**：闭域 QA，提供检索上下文，模拟 RAG 场景。
- **PopQA / Biography / PubHealth / ARC-Challenge**：覆盖短文本和长文本生成，被 CRAG 等工作广泛使用。
- **RAGTruth Benchmark**：专门为 RAG 幻觉检测设计，包含词级别的精细标注。
- **RGB (RAG Benchmark)**：Cleanlab 发布的基准，覆盖 PubMedQA、DROP、COVID-QA、FinanceBench。

---

## 7. 研究不足与未来方向

基于上述分析，我们识别出以下研究空白与挑战：

### 7.1 跨领域泛化

现有幻觉检测器通常在单一领域（如维基百科、医学摘要）上训练，向法律、金融等专业领域的迁移性能缺乏充分验证。RAGTruth 的数据主要来自 QA、摘要和数据到文本三种任务，更广泛的任务类型覆盖是未来方向。

### 7.2 实时检测效率

Self-Consistency CoT（多次采样+投票）和 Agentic RAG（多轮检索-验证）的计算开销较大，难以满足实时对话系统的延迟要求。Token 级的概率归因方法（如 SPAD）在效率上具有优势，但精度略低于 LLM-as-Judge 方法，精度-效率的平衡仍是开放问题。

### 7.3 多语言与跨文化幻觉

当前研究几乎完全集中于英语场景。中文 RAG 系统面临额外的挑战：中文的知识库建设相对滞后，且中文 LLM 的幻觉模式可能与英文模型存在结构性差异。针对中文的 RAG 幻觉检测和缓解研究几乎空白。

### 7.4 归因的可解释性

尽管归因技术能够将生成内容映射到检索片段，但现有方法对"为什么模型选择忽略检索内容而依赖参数化知识"的解释能力有限。ReDeEP 的因果分析提供了初步洞察 [^3]，但距离实用的可解释归因系统仍有距离。

### 7.5 幻觉评估标准的统一

不同工作使用了多样化的评价指标（一致性评分、NLI 矛盾分数、AUROC、Precision/Recall/F1 等），指标之间的可比较性有限。亟须建立标准化的 RAG 幻觉评估协议，包括统一的测试集、指标体系和显著性检验方法。

---

## 8. 结论

RAG 中的幻觉问题是 LLM 可信度研究的核心议题之一。本文基于 2023–2025 年间的代表性工作，梳理了从幻觉分类、检测到缓解的完整研究图景：

1. **分类**：知识型-逻辑型二分法和 RAGTruth 四分类体系为研究提供了概念基础。
2. **检测**：LLM-as-Judge（如 Self-Consistency CoT）在精度上领先，token 级归因方法（如 SPAD）在效率上占优，NLI 方法在可解释性上具有优势。
3. **缓解**：Self-RAG 的反思机制、CRAG 的分级纠正策略和 Agentic RAG 的多轮验证代表了三条互补的技术路线；归因技术通过建立内容-来源映射在源头上约束幻觉。
4. **评估**：TruthfulQA、HaluEval、RAGTruth 等基准覆盖了从开放域到闭域、从响应级到词级的评估需求，但评估标准的统一仍是待解决的问题。

RAG 幻觉研究的未来将在"检测-缓解-归因"三者之间形成更紧密的闭环：检测信号驱动检索纠正，归因链为检测提供可解释证据，缓解策略根据检测反馈动态调整。这一闭环的系统实现将是 RAG 走向高可靠性应用的关键一步。

---

## 参考文献

[^1]: Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., Dai, Y., Sun, J., Wang, M., & Wang, H. (2024). Retrieval-Augmented Generation for Large Language Models: A Survey. *arXiv preprint*, arXiv:2312.10997. https://arxiv.org/abs/2312.10997

[^2]: Liu, N., He, S., Sim, R. H. L., Yang, Y., Ren, P., & Xu, Z. (2024). How faithful are RAG models? Quantifying the tug-of-war between RAG and LLMs' internal prior. *arXiv preprint*, arXiv:2404.10198. https://arxiv.org/abs/2404.10198

[^3]: Anonymous. (2025). ReDeEP: Detecting Hallucination in RAG via Mechanistic Interpretability. *ICLR 2025*. https://openreview.net/pdf?id=ztzZDzgfrh

[^4]: Li, Z., Fu, J., Verma, S., Buitelaar, P., & Liu, W. (2025). Mitigating Hallucination in Large Language Models (LLMs): An Application-Oriented Survey on RAG, Reasoning, and Agentic Systems. *arXiv preprint*, arXiv:2510.24476. https://arxiv.org/abs/2510.24476

[^5]: Niu, C., Wu, Y., Zhong, R., Zhu, J., Xu, W., Kashyap, S., ... & Meier-Hellstern, K. (2024). RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models. In *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (ACL 2024)*, pp. 10862–10878. DOI: 10.18653/v1/2024.acl-long.585. https://arxiv.org/abs/2401.00396

[^6]: Anonymous. (2025). SPAD: Seven-Source Token Probability Attribution with Syntactic Aggregation for Detecting Hallucinations in RAG. *arXiv preprint*, arXiv:2512.07515. https://arxiv.org/abs/2512.07515

[^7]: Chen, M. (2024). Benchmarking Hallucination Detection Methods in RAG. *Towards Data Science*. (数据综合自该基准测试报告)

[^8]: Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2023). Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection. *arXiv preprint*, arXiv:2310.11511. https://arxiv.org/abs/2310.11511

[^9]: Yan, S.-Q., Gu, J.-C., Zhu, Y., & Ling, Z.-H. (2024). Corrective Retrieval Augmented Generation. *arXiv preprint*, arXiv:2401.15884. https://arxiv.org/abs/2401.15884

[^10]: Anonymous. (2025). Attribution Techniques for Mitigating Hallucinated Information in RAG Systems: A Survey. *arXiv preprint*, arXiv:2601.19927 [待核验]. https://arxiv.org/abs/2601.19927

[^11]: Anonymous. (2025). SSFO: Self-Supervised Faithfulness Optimization. *arXiv preprint*, arXiv:2508.17225. https://arxiv.org/abs/2508.17225

[^12]: Anonymous. (2025). Token-Guard: Towards Token-Level Hallucination Control via Self-Checking Decoding. *arXiv preprint*, arXiv:2601.21969. https://arxiv.org/abs/2601.21969

---

## 附录：文献检索记录

| 检索词 | 数据库 | 日期 | 代表性命中 |
|--------|--------|------|-----------|
| RAG hallucination survey 2024 2025 | Web/arXiv | 2026-06-02 | [^1] [^4] |
| hallucination detection mitigation RAG benchmark | Web/arXiv | 2026-06-02 | [^5] [^7] |
| RAG hallucination taxonomy classification | Web/Semantic Scholar | 2026-06-02 | [^4] [^5] [^10] |
| Self-RAG CRAG hallucination 2024 | Web/arXiv | 2026-06-02 | [^8] [^9] |

**纳入标准**：2023–2025 年发表；与 RAG 幻觉检测或缓解直接相关；可获取完整 PDF 或可靠摘要；来自 arXiv、ACL、ICLR、NeurIPS Workshop 等经同行评审或高引用预印本。

**排除标准**：仅提及幻觉但未深入讨论 RAG 场景；纯商业产品白皮书无公开实验数据；无法获取摘要或全文以核验核心主张。

---

## 附录：图表素材清单

| 来源文献 | PDF URL | 本地 PDF | 抽取目录 | 图题/页码 | 最终处理 |
|----------|---------|----------|----------|-----------|----------|
| Gao et al. (2024) [^1] | https://arxiv.org/pdf/2312.10997 | papers/rag_survey_2312.10997.pdf | extracted/rag_survey/ | Fig.2 p.3, Fig.3 p.4 | 原图已插入 + 重绘图已插入 |
| Asai et al. (2023) [^8] | https://arxiv.org/pdf/2310.11511 | papers/self_rag_2310.11511.pdf | extracted/self_rag/ | Fig.1 p.2 | 原图已插入（页面渲染）+ 重绘图已插入 |
| Yan et al. (2024) [^9] | https://arxiv.org/pdf/2401.15884 | papers/crag_2401.15884.pdf | extracted/crag/ | Fig.2 p.4 | 原图已插入 + 重绘图已插入 |
| Niu et al. (2024) [^5] | https://arxiv.org/pdf/2401.00396 | papers/ragtruth_2401.00396.pdf | extracted/ragtruth/ | Fig.1 p.4 | 原图已插入 + 重绘图已插入 |
| Li et al. (2025) [^4] | https://arxiv.org/pdf/2510.24476 | papers/hallucination_survey_2510.24476.pdf | extracted/hallucination_survey/ | Fig.1 p.2 | 原图已插入（页面渲染）+ 重绘图已插入 |
| — (综述原创) | — | — | — | 图 9, 14, 15 | 综述原创 matplotlib 图表 |

---

> **免责声明**：本文为基于公开可获取文献的学术综述草稿。文中使用的论文原图来自开放获取预印本（arXiv），版权归原作者所有。在正式出版或投稿前，请务必确认各原图的复用授权。所有重绘图均为根据原图或文献整理的原创图示，用于综述综合目的。综述中的定性评分和对比数据为基于多篇文献的近似估计，不应被视为精确实验指标。

---

*综述生成日期：2026-06-02 | 工具：Claude Code literature-review-skill | 引用格式：APA-style 脚注*
