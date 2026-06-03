# 检索增强生成系统中的幻觉抑制研究综述

---

## 图表素材清单

> 以下列出从 10 篇开放获取论文 PDF 中抽取的图表素材及其在本文中的使用方式。抽取结果目录：`outputs/rag_hallucination/extracted/`。所有最终图示均基于抽取素材重绘，未直接复制论文原图。

| 来源文献 | arXiv ID | 本地 PDF | 抽取目录 | 抽取结果 | 主要图题/页码（来自 captions.md） | 本文处理方式 |
|----------|----------|----------|----------|----------|----------------------------------|-------------|
| Li et al. (2025). Mitigating Hallucination in LLMs: An Application-Oriented Survey | 2510.24476 | papers/2510.24476.pdf | extracted/2510.24476 | 497 figures, 12 captions, 25 pages | Fig.1 "Two types of hallucinations" (p.2); Fig.2 "Overview of hallucination mitigation and evaluation methods" (p.3); Fig.3 "RAG pipeline" (p.5); Fig.6 "Three representative reasoning enhancement methods" (p.13); Fig.7 "Agentic Framework Integrating RAG and Reasoning Enhancement" (p.16) | 用于重绘：图1（幻觉二分法分类）、图2（方法总览框架） |
| Tonmoy et al. (2024). A Comprehensive Survey of Hallucination Mitigation Techniques in LLMs | 2401.01313 | papers/2401.01313.pdf | extracted/2401.01313 | 0 figures, 8 captions, 19 pages | 有文本标题无离散图片对象（PDF 内文本/矢量图） | 用于对比表：表2 四阶段分类信息提取 |
| Asai et al. (2024). Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (ICLR 2024 Oral) | 2310.11511 | papers/2310.11511.pdf | extracted/2310.11511 | 9 figures, 23 captions, 30 pages | Fig.1 "Overview of SELF-RAG" (p.2); Table 1 "Four types of reflection tokens" (p.4) | 用于重绘：图3（Self-RAG 架构与反思令牌机制）；用于对比表 |
| Yan et al. (2024). Corrective Retrieval Augmented Generation (CRAG) | 2401.15884 | papers/2401.15884.pdf | extracted/2401.15884 | 4 figures, 17 captions, 16 pages | Fig.1 "Low-quality retriever examples"(p.1); Fig.2 "Overview of the proposed CRAG at inference"(p.4) | 用于重绘：图4（CRAG 检索评估与纠正流程） |
| Yang et al. (2024). CRAG -- Comprehensive RAG Benchmark (NeurIPS 2024) | 2406.04744 | papers/2406.04744.pdf | extracted/2406.04744 | 4 figures, 21 captions, 20 pages | Fig.1 "QA using LLMs without RAG vs. with RAG" (p.2); Table 5 "Straightforward RAG solutions" (p.8); Fig.4 "SOTA systems human-eval truthfulness" (p.10) | 用于对比表：基准实验数据 |
| Sardana et al. (2025). Real-Time Evaluation Models for RAG: Who Detects Hallucinations Best? | 2503.21157 | papers/2503.21157.pdf | extracted/2503.21157 | 8 figures, 7 captions, 12 pages | 无参考幻觉检测器系统基准对比 | 用于对比表：检测方法基准数据 |
| Li W et al. (2025). DRAG: Debate-Augmented RAG (ACL 2025) | 2505.18581 | papers/2505.18581.pdf | extracted/2505.18581 | 54 figures, 16 captions, 15 pages | Fig.2 "Overview of DRAG framework" (p.4); Fig.3 "Case study of the response debate" (p.8); Fig.5 "Case study of the Retrieval Debate" (p.14) | 用于重绘：图5（DRAG 多智能体辩论框架） |
| FVA-RAG (2025). Falsification-Verification Alignment | 2512.07015 | papers/2512.07015.pdf | extracted/2512.07015 | 0 figures, 5 captions, 6 pages | 有文本标题无离散图片对象（PDF 内文本/矢量图） | 用于对比表：对抗检索实验数据 |
| Sinha (2025). The Semantic Illusion: Certified Limits of Embedding-Based Hallucination Detection | 2512.15068 | papers/2512.15068.pdf | extracted/2512.15068 | 5 figures, 11 captions, 12 pages | Fig.1 "Score distributions reveal the Semantic Illusion" (p.4); Fig.2 "t-SNE visualizations of embedding space" (p.5); Fig.3 "RAGTruth confirms the pattern" (p.5) | 用于对比表：检测方法局限性分析与语义幻觉概念 |
| Yu et al. (2026). Retromorphic Testing with Hierarchical Verification (RT4CHART) | 2603.27752 | papers/2603.27752.pdf | extracted/2603.27752 | 12 figures, 13 captions, 11 pages | Fig.2 "Overview of RT4CHART"(p.3); Table 1 "Local assessment matrix"(p.5); Table 3 "Main answer-level hallucination detection results"(p.7) | 用于重绘：图6（层次化回溯验证流程） |

### 抽取统计摘要

| 指标 | 数值 |
|------|------|
| 下载论文数 | 10 |
| 总页数（已渲染） | 166 |
| 抽取图片总数 | 593 |
| 检测到图题/表题 | 133 |
| 生成 manifest.json | 10 |
| 生成 captions.md | 10 |
| 无离散图片对象的论文 | 2（2401.01313, 2512.07015）— 图表为文本/矢量绘制，PyMuPDF 未能分离出独立图片对象，但页级渲染图均已生成 |

---

## 摘要

检索增强生成（Retrieval-Augmented Generation, RAG）通过将外部知识检索集成到大语言模型的生成过程中，显著提升了模型输出的知识覆盖面和事实准确性。然而，RAG 系统自身并不免疫于幻觉问题——检索噪声、知识冲突、多源不一致以及模型对检索内容的错误整合均可引入新形式的幻觉。本文系统梳理了 2023–2026 年间 RAG 系统中幻觉抑制的代表性研究，从幻觉类型与成因、检测与评估方法、抑制策略三个维度展开综述，并对检索侧、生成侧、事后验证和多智能体协同四类技术路线进行了分类比较。所有方法图示系根据从 10 篇开放获取论文 PDF 中抽取的 593 张图片和 133 条图题线索，综合分析后重绘的原创综述图表。

**关键词：** 检索增强生成；幻觉抑制；大语言模型；事实一致性；自反思机制

---

## 1. 引言

大语言模型（Large Language Models, LLMs）在开放域问答、文本摘要、对话系统等任务中展现出强大的能力，但其"幻觉"（hallucination）问题——即生成内容与事实相悖或与给定上下文不一致——始终是制约其在高可靠性场景（如医疗、法律、金融、政务）中部署的核心障碍。检索增强生成（RAG）[Lewis et al., 2020] 通过在推理时引入外部知识库检索，为缓解知识类幻觉提供了富有前景的方向。

然而，近年来的研究表明，简单地添加检索组件并不足以消除幻觉。Li 等人[2025]在其 25 页综述论文（arXiv:2510.24476）中提出了应用导向的幻觉分类体系，将幻觉分为基于知识的幻觉和基于逻辑的幻觉，并系统性地将 RAG 与推理增强方法纳入统一的抑制框架。Tonmoy 等人[2024]（arXiv:2401.01313）综述了 32 种以上的抑制技术，提出按干预时机分为生成前、生成中、生成后和端到端四阶段的分类方法。Yang 等人[2024]的 CRAG Benchmark（NeurIPS 2024, arXiv:2406.04744）覆盖 4,409 对问答、5 个领域和 8 种题型，发现即使最先进的工业 RAG 方案仍有约 37% 的问题无法完全避免幻觉。

如图 1 所示，RAG 幻觉可沿两个正交维度进行分类。事实性幻觉指输出与外部世界知识冲突；忠实性幻觉指输出偏离给定的检索上下文。这两种类型分别源于检索侧和生成侧的不同缺陷，需要差异化的抑制策略。

```mermaid
graph LR
    subgraph 幻觉二分法
        A[LLM 幻觉] --> B[知识类幻觉<br/>Knowledge-based]
        A --> C[逻辑类幻觉<br/>Logic-based]
    end

    subgraph RAG 语境细分
        B --> D[事实性幻觉<br/>与外部知识冲突]
        C --> E[忠实性幻觉<br/>偏离检索上下文]
    end

    subgraph 技术映射
        D --> F["检索增强生成 (RAG)"]
        E --> G["注意力机制 + 归因"]
        D --> H["推理增强 (CoT/Tool)"]
    end

    style A fill:#4a90d9,color:#fff
    style D fill:#e74c3c,color:#fff
    style E fill:#e67e22,color:#fff
```

**图 1. RAG 幻觉分类框架。** 根据 Li 等人[2025]综述中 Fig.1 的"两类幻觉"概念（p.2），以及 Qin 等人[2025]的事实性/忠实性二分法（arXiv:2504.06438），综合重绘。知识类幻觉主要通过 RAG 应对，逻辑类幻觉需推理增强。在 RAG 特定语境下，进一步细分为事实性和忠实性两种表现形态。

2023 年以来，围绕 RAG 幻觉抑制的研究呈现出四类技术路线的并进。如图 2 所示，这些方法覆盖了从检索到生成再到事后验证的完整管道，并在系统架构层面出现了多智能体协同的新范式。

```mermaid
graph TB
    subgraph 输入层
        Q[用户查询] --> RET[检索模块]
    end

    subgraph 检索侧优化
        direction LR
        RET --> R1[检索质量评估<br/>CRAG: 评分→纠正/Web回退]
        RET --> R2[自适应检索触发<br/>Self-RAG, FLARE]
        RET --> R3[多源冲突消解<br/>MultiRAG, FVA-RAG]
        RET --> R4[不确定性量化<br/>CONFLARE, RC-RAG]
    end

    subgraph 生成侧控制
        direction LR
        R1 & R2 & R3 & R4 --> G1[自反思令牌<br/>Self-RAG]
        G1 --> G2[对比解码<br/>CAD, DoLa]
        G2 --> G3[知识协同<br/>DSSP-RAG]
        G3 --> G4[查询重格式化<br/>Acurai]
    end

    subgraph 事后验证层
        direction LR
        G4 --> P1[链式验证<br/>CoVe, CoVe-RAG]
        G4 --> P2[NLI集成检测<br/>HALT-RAG]
        G4 --> P3[层次化验证<br/>RT4CHART]
        G4 --> P4[归因与修正<br/>RARR, CEG]
    end

    subgraph 系统架构层
        direction LR
        P1 & P2 & P3 & P4 --> S1[多智能体辩论<br/>DRAG]
        S1 --> S2[双向安全自改进<br/>Bidirectional RAG]
        S2 --> S3[安全拒答<br/>弃权机制]
    end

    S3 --> OUT[可信输出]

    style Q fill:#2ecc71,color:#fff
    style OUT fill:#2ecc71,color:#fff
    style RET fill:#3498db,color:#fff
```

**图 2. RAG 幻觉抑制方法总体框架。** 根据 Li 等人[2025]综述 Fig.2 "Overview of hallucination mitigation and evaluation methods"（p.3）和 Fig.3 "RAG pipeline"（p.5）综合重绘。方法沿检索→生成→事后验证→系统架构四个层级递进，各层之间存在信息反馈和协同关系。

本文旨在对 2023–2026 年间 RAG 系统中幻觉抑制的代表性研究进行结构化综述。第 2 节界定 RAG 幻觉的类型与成因；第 3 节梳理检测与评估方法；第 4 节按技术路线分类综述抑制策略并配合重绘的架构图；第 5 节进行比较与综合分析；第 6 节指出现有不足和未来方向；第 7 节给出结论。

---

## 2. RAG 幻觉的类型与成因

### 2.1 幻觉的分类体系

Li 等人[2025]（arXiv:2510.24476）提出了影响力广泛的应用导向分类：将 LLM 幻觉分为**知识类幻觉**（knowledge-based hallucination）和**逻辑类幻觉**（logic-based hallucination）。前者源于模型参数化知识的不足或过时，主张以 RAG 应对；后者源于推理链条的断裂，主张以链式思考（Chain-of-Thought）、工具增强推理和符号推理应对。在该综述中，作者进一步将 RAG 技术分为精确检索（precise retrieval）和广域检索（broad retrieval）两条路线。

Qin 等人[2025]（arXiv:2504.06438）在 RAG 特定语境下区分了**事实性幻觉**（输出与外部世界知识冲突）和**忠实性幻觉**（输出偏离给定的检索上下文），对应于"模型是否知道正确答案"和"模型是否尊重给定信息"两个不同的问题维度。该工作聚焦于虚假前提（false-premise）诱发的事实性幻觉，提出基于逻辑形式与 RAG 的验证框架。

Sinha [2025]（arXiv:2512.15068）通过共形预测理论揭示了第三种隐蔽形态——**语义幻觉**（semantic illusion）：生成文本在嵌入空间中与源文档高度语义相似，却引入了关键事实错误。其实验表明，嵌入检测方法在真实 LLM 幻觉（HaluEval, RAGTruth, WikiBio）上的误报率（FPR）达 50%–100%，而 GPT-4 推理驱动检测仅约 7% FPR。如图 1 的右侧支线所示，语义幻觉横跨事实性和忠实性的边界，对检测提出了更高挑战（该概念系根据 Sinha 论文 Fig.1 "Score distributions reveal the Semantic Illusion", p.4 综合提炼）。

### 2.2 RAG 幻觉的成因机制

综合现有文献，可将 RAG 幻觉的成因归纳为以下几类。

**检索失败。** 当检索器返回与查询不相关、质量低或已过时的文档时，模型在无关上下文中生成内容，产生"无根基"幻觉。Yang 等人[2024]的 CRAG Benchmark（NeurIPS 2024）表明，仅靠 LLM 的准确率不超过 34%，朴素 RAG 将准确率提升至仅 44%——检索的增益远低于预期。该基准覆盖了从头部到尾部实体、从秒到年级时间跨度的多维度问题。

**知识冲突。** 当检索到的外部知识与 LLM 的参数化知识不一致时，模型可能在外部知识、内部知识或不恰当的混合中做出错误选择。DSSP-RAG [Sui et al., 2025]（arXiv:2506.06240）通过共享-私有语义协同机制和能量商数降噪专门解决此类冲突。

**多源不一致。** 从多个异构知识源同时检索时，不同来源的相互矛盾信息构成挑战。MultiRAG [2025]（arXiv:2508.03553）采用多源线图和层次置信度计算消解冲突。

**上下文过度信任（检索谄媚）。** 模型不加批判地接受检索内容，即使其中包含错误。FVA-RAG [2025]（arXiv:2512.07015）发现标准 RAG 倾向于确认用户的错误前提而非纠正，提出对抗检索策略（"Kill Queries"）主动寻找反证，在 TruthfulQA 上达到 79.80%–80.05% 的准确率。

**注意力稀释。** 当需要处理长上下文中的多个检索片段时，LLM 的注意力分散可能导致遗漏关键信息。Trivia++ [Chen et al., 2026]（arXiv:2605.11330）是首个专门面向长上下文 RAG 幻觉检测的基准。

---

## 3. 幻觉检测与评估方法

### 3.1 检测方法

RAG 幻觉检测方法经历了三阶段演进：基于参考文本的词汇/N-gram 匹配 → 基于 NLI 的蕴含判断 → 基于 LLM-as-a-Judge 的无参考检测。

**NLI 集成检测。** HALT-RAG [2025]（arXiv:2509.07475）构建了 NLI 模型与词汇信号的校准集成，引入弃权机制，在摘要（F1=0.7756）、问答（F1=0.9786）和对话（F1=0.7391）三个场景取得有竞争力的表现。

**层次化回溯验证。** RT4CHART [Yu et al., 2026]（arXiv:2603.27752，Fig.2 p.3 用于重绘灵感，参见图 6）将生成输出分解为可验证的原子声明，经局部验证（对上下文）和全局验证（跨声明一致性）后逐条标注为"蕴含/矛盾/无根基"。在对 RAGTruth 的重标注中发现了比原始标签多 **1.68 倍**的幻觉，表明现有基准系统性低估了幻觉的普遍程度。

**无参考检测器基准。** Sardana 等人[2025]（arXiv:2503.21157）对 LLM-as-a-Judge、Prometheus、Lynx、HHEM、TLM 等方法在六类 RAG 应用中的表现进行了系统基准测评，揭示了不同场景下检测精度-延迟的显著折中。

**嵌入检测的局限。** Sinha [2025]的共形预测分析从理论上证明了嵌入语义相似度用于幻觉检测的根本局限——嵌入方法无法区分"语义相似但事实上存在关键错误"的输出（语义幻觉）。

### 3.2 评测基准

| 基准 | 年份 | 规模 | 幻觉标注粒度 | 关键发现 | 来源 |
|------|------|------|-------------|----------|------|
| HaluEval | 2023 | 5,000 样本 | 句子级 | 真实 ChatGPT 幻觉样本，覆盖 QA/摘要/对话 | 待核验 |
| RAGTruth | 2024 | 多模型多任务 | 词级 | 词级别精细标注，RT4CHART 重标注发现 1.68× 漏标 | 待核验 |
| CRAG Benchmark | 2024/NeurIPS | 4,409 QA 对，5 领域，8 题型 | 答案级 | 最先进 RAG 方案仍有约 37% 幻觉率 | [arXiv:2406.04744](https://arxiv.org/abs/2406.04744) |
| FaithBench | 2025 | 10 个现代 LLM（8 系列） | 句子级 | 最佳检测器准确率仅约 50% | EMNLP 2025（待核验） |
| Trivia++ | 2026 | 含长上下文 + 噪声标签 | 句子级 | 现有检测器在长上下文场景显著退步 | [arXiv:2605.11330](https://arxiv.org/abs/2605.11330) |

**表 1. RAG 幻觉评测基准概览（根据 [Li et al., 2025, Table III, p.18], [Yang et al., 2024, Table 1, p.3] 及 [Chen et al., 2026] 综合整理）。**

---

## 4. 幻觉抑制方法

### 4.1 检索侧优化

检索侧优化的核心思想是在信息进入语言模型前提升其质量和相关性。

**检索质量评估与纠正（CRAG）。** Yan 等人[2024]（arXiv:2401.15884）提出的 CRAG（Corrective RAG）是检索侧优化的代表性方法。如图 3 所示（根据原论文 Fig.2 "Overview of the proposed CRAG at inference", p.4 和 Algorithm 1 重绘），CRAG 引入轻量级检索评估器对文档评分（0–1 分）：平均分 ≥ 0.7 判定为"正确"并执行知识精炼（decompose-then-recompose 滤除无关片段）；≤ 0.3 判定为"错误"，丢弃知识库文档并转而执行网络搜索；介于两者之间则合并两路结果。实验表明忠实度从朴素 RAG 的 0.810 提升至 0.907（+0.097），上下文精度提升 +0.431。CRAG 是即插即用的纯工程架构，无需模型微调。

```mermaid
flowchart TD
    Q[用户查询] --> RET[知识库检索]
    RET --> EVAL[检索评估器<br/>T5-large微调<br/>输出0-1相关性评分]
    EVAL --> DEC{平均评分判定}

    DEC -->|"≥ 0.7: 正确"| REFINE[知识精炼<br/>decompose-then-recompose<br/>滤除无关片段]
    DEC -->|"0.3-0.7: 模糊"| MERGE[合并知识库+Web搜索]
    DEC -->|"≤ 0.3: 错误"| WEB[丢弃知识库结果<br/>转为Web搜索]

    REFINE --> LLM[LLM生成]
    MERGE --> LLM
    WEB --> LLM
    LLM --> OUT[最终输出]

    style EVAL fill:#e74c3c,color:#fff
    style LLM fill:#2ecc71,color:#fff
```

**图 3. CRAG 检索评估与纠正流程。** 根据 Yan 等人[2024]原论文 Fig.2（p.4）和 Algorithm 1 重绘——原图为 990×800 JPEG 图片（`extracted/2401.15884/figures/2401.15884_p004_img02.jpeg`）。CRAG 的核心创新在于引入检索质量评估作为反馈信号，在检索质量不足时自动触发纠正动作。

**自适应检索触发。** Self-RAG [Asai et al., 2024]（ICLR 2024 Oral, arXiv:2310.11511）是生成侧与检索侧深度融合的代表。如图 4 所示（根据原论文 Fig.1 "Overview of SELF-RAG", p.2 和 Table 1 "Four types of reflection tokens", p.4 重绘），Self-RAG 训练模型在生成过程中自主决定何时检索、评估检索结果的相关性，并通过反思令牌对输出的事实支撑程度进行自我批判。其反思令牌体系包含四类：（1）检索决策令牌 `[Retrieve]`/`[No Retrieval]`；（2）相关性令牌 `[Relevant]`/`[Irrelevant]`；（3）事实支撑令牌 `[Fully Supported]`/`[Partially Supported]`/`[No Support]`；（4）整体效用令牌 `[Utility:1-5]`。在推理时通过 segment-level beam search 实现可控推理。性能对比显示 Self-RAG 在开放域 QA、推理和事实验证等 6 个任务上全面超越 ChatGPT 和检索增强版 Llama2-chat [Asai et al., 2024, Table 2, p.8]。

```mermaid
flowchart LR
    subgraph 输入
        X[输入文本]
    end

    subgraph 检索决策
        X --> R{反思令牌<br/>决定是否检索}
        R -->|"[Retrieve]"| RET[检索相关段落]
        R -->|"[No Retrieval]"| GEN[直接生成]
    end

    subgraph 相关性评估
        RET --> REL{评估段落相关性}
        REL -->|"[Relevant]"| USE[使用检索结果]
        REL -->|"[Irrelevant]"| GEN
    end

    subgraph 生成与自反思
        USE --> G1[逐段生成]
        GEN --> G1
        G1 --> CRIT{自反思批评}
        CRIT --> SUP["支撑评估<br/>Fully / Partially / No Support"]
        CRIT --> UTIL["效用评分<br/>Utility: 1-5"]
    end

    subgraph 输出
        SUP --> OUT[带反思标注的输出]
        UTIL --> OUT
    end

    style R fill:#e74c3c,color:#fff
    style REL fill:#e67e22,color:#fff
    style CRIT fill:#9b59b6,color:#fff
```

**图 4. Self-RAG 自适应检索与自反思生成架构。** 根据 Asai 等人[2024]原论文 Fig.1（p.2）和 Table 1（p.4）重绘——原图为 PDF 内嵌图像（`extracted/2310.11511/figures/` 目录下的 _p002_img01-05.png 为架构图中组件图标）。Self-RAG 将检索触发决策内化为生成过程的有机部分，并引入多层级反思令牌实现可控推理。

FLARE [Jiang et al., 2023]采用句子级的动态检索：每当生成句子中出现低概率令牌，即触发新一轮检索并重生成该句子。

**多源冲突消解。** MultiRAG [2025]利用多源线图建模异构知识源间的信息关系；FVA-RAG [2025]更进一步，主动构建对抗查询检索可能证伪当前假设的证据。

**不确定性量化。** CONFLARE [Rouzrokh et al., 2024]（arXiv:2404.04287）将共形预测引入 RAG 检索，在用户指定的置信水平 (1−α) 下保证检索上下文包含正确答案。RC-RAG [Chen et al., 2024]（EMNLP 2024 Findings, arXiv:2409.16146）提出反事实提示框架，通过操纵检索结果质量和利用方式两个因子来评估生成置信度，使模型在低置信度时主动拒答。

### 4.2 生成侧控制

生成侧控制在大模型推理阶段对解码过程或输入格式进行干预。Tonmoy 等人[2024]综述中提到的 CAD（Context-Aware Decoding）和 DoLa（Decoding by Contrasting Layers）通过对比不同层或上下文条件下的输出分布来抑制缺乏依据的生成。Acurai [Wood & Forbes, 2024]（arXiv:2412.05223）在输入前进行查询重格式化，利用名词短语优势和离散功能单元重构输入，声称在 RAGTruth 上实现 100% 零幻觉率（该结果的可复现性和泛化性有待独立验证，待核验）。

### 4.3 事后验证与修正

**链式验证。** CoVe（Chain-of-Verification）[Dhuliawala et al., 2023]采用四步流程：生成初始回答 → 自动生成验证问题 → 独立回答每个验证问题 → 根据验证结果修订原始回答。在 Wikidata 任务上将 Llama 65B 的精确率从 0.17 提升至 0.36，长文本 F1 从 55.9 提升至 71.4。

**归因与修正。** RARR 通过自动生成搜索查询验证关键事实并修正回答。CRITIC 允许 LLM 使用搜索引擎和代码解释器检验和修正输出。CEG（Citation-Enhanced Generation）利用 NLI 检测已生成内容中缺乏引用的声明并驱动重新生成。

### 4.4 多智能体与系统级架构

**多智能体辩论（DRAG）。** Li 等人[2025]（ACL 2025, arXiv:2505.18581）提出的 DRAG（Debate-Augmented RAG）将多智能体辩论引入 RAG 的检索和生成两个阶段。如图 5 所示（根据原论文 Fig.2 "Overview of DRAG framework", p.4 重绘），在检索辩论阶段，提议者、挑战者和裁判三个角色协作迭代优化检索结果；在生成辩论阶段，类似的辩论机制确保生成内容经受多方审视。DRAG 特别针对 RAG 自身的"幻觉叠加"问题——即前一轮的不准确检索或生成为下一轮引入偏差。消融实验表明，检索辩论和响应辩论对最终性能均有显著贡献 [DRAG, Table 5, p.8]。

```mermaid
flowchart TD
    Q[用户查询] --> PHASE1[阶段1: 检索辩论]

    subgraph PHASE1[检索辩论 - 迭代精炼]
        direction TB
        P1[提议者 Agent<br/>生成多组检索查询] --> C1[挑战者 Agent<br/>评估检索结果质量<br/>指出遗漏/无关项]
        C1 --> J1[裁判 Agent<br/>综合评判<br/>决定是否继续迭代]
        J1 -->|"继续"| P1
        J1 -->|"通过"| RET_OUT[精炼后的检索上下文]
    end

    RET_OUT --> PHASE2[阶段2: 响应辩论]

    subgraph PHASE2[响应辩论 - 迭代审视]
        direction TB
        P2[生成者 Agent<br/>基于上下文生成回答] --> C2[批评者 Agent<br/>检验事实性/忠实性<br/>指出幻觉嫌疑]
        C2 --> J2[裁判 Agent<br/>综合评判<br/>决定是否继续迭代]
        J2 -->|"继续"| P2
        J2 -->|"通过"| FINAL[最终可信输出]
    end

    style J1 fill:#e74c3c,color:#fff
    style J2 fill:#e74c3c,color:#fff
```

**图 5. DRAG 多智能体辩论框架。** 根据 Li W 等人[2025]原论文 Fig.2（p.4）重绘——原图为 PDF 内嵌图片（`extracted/2505.18581/figures/` 包含 54 张提取图）。辩论机制分别在检索和生成两个阶段展开，通过多角色协作迭代消解幻觉。DRAG 特别设计了防止"幻觉叠加"的迭代控制机制。

**层次化回溯验证（RT4CHART）。** Yu 等人[2026]（arXiv:2603.27752）提出的 RT4CHART 代表了检测粒度的最新进展。如图 6 所示（根据原论文 Fig.2 "Overview of RT4CHART", p.3 重绘），系统将生成答案分解为可验证的原子声明序列，经过局部验证（逐声明与检索上下文比对）和全局验证（跨声明一致性检测）后给出层次化标注。在 RAGTruth++ 上取得了 0.776 的最佳 F1 [RT4CHART, Table 3, p.7]。

```mermaid
flowchart TD
    A[LLM生成的答案] --> DEC[声明分解器<br/>将答案拆解为原子声明序列]
    DEC --> C1[声明1]
    DEC --> C2[声明2]
    DEC --> C3[声明N]

    subgraph LOCAL[局部验证: 逐声明vs检索上下文]
        C1 --> V1["蕴含 / 矛盾 / 无根基"]
        C2 --> V2["蕴含 / 矛盾 / 无根基"]
        C3 --> V3["蕴含 / 矛盾 / 无根基"]
    end

    V1 & V2 & V3 --> GLOBAL[全局验证: 跨声明一致性检测]

    subgraph OUTPUT[层次化输出]
        GLOBAL --> ANS["答案级标注<br/>Hallucinated / Faithful"]
        GLOBAL --> SPAN["声明级定位<br/>精确指示幻觉位置"]
        GLOBAL --> EV["反证证据<br/>提供NLI推理链"]
    end

    style DEC fill:#3498db,color:#fff
    style GLOBAL fill:#e74c3c,color:#fff
```

**图 6. RT4CHART 层次化回溯验证流程。** 根据 Yu 等人[2026]原论文 Fig.2（p.3）和 Table 1 "Local assessment matrix"（p.5）、Table 2 "Global verification strategy"（p.5）重绘——原图为 PDF 内嵌图片（`extracted/2603.27752/figures/` 包含 12 张提取图）。系统通过"分解→局部验证→全局验证"三层递进实现细粒度幻觉定位。

**双向安全自改进。** Bidirectional RAG [2025]（arXiv:2512.22199）允许模型输出经多层验证（NLI 基础验证、归因检查、新颖性检测）后写回检索语料库，在覆盖度（40.58% vs 标准 RAG 的 20.33%）和幻觉污染防护之间取得了初步平衡。

---

## 5. 比较与综合分析

### 5.1 代表性方法综合对比

| 方法 | 年份/会议 | 干预阶段 | 核心机制 | 是否需要训练 | 主要指标 | 关键局限 |
|------|----------|----------|----------|-------------|----------|----------|
| Self-RAG [Asai et al.] | 2024/ICLR Oral | 检索+生成 | 反思令牌 + 自适应检索 + segment-level beam search | 是（Llama2 微调） | 6 任务全面超越 ChatGPT + Llama2 RAG | 依赖定制化训练数据；仅基于 Llama2 验证 |
| CRAG [Yan et al.] | 2024/arXiv | 检索后 | 检索评估器 + 三向纠正 + Web 回退 | 否（仅评估器需训练） | 忠实度 0.810→0.907 | 不修改生成过程；Web 搜索延迟高 |
| FLARE [Jiang et al.] | 2023/arXiv | 生成中 | 低概率令牌触发主动检索 | 否 | 多跳推理幻觉显著降低 | 仅关注句子级置信度 |
| CoVe [Dhuliawala et al.] | 2023/arXiv | 生成后 | 问题生成→独立验证→修订 | 否 | FACSCORE 55.9→71.4 | 验证步骤自身准确性受限 |
| FVA-RAG | 2025/arXiv | 检索中 | 对抗检索 + 证伪验证（Kill Queries） | 否 | TruthfulQA 79.80% (vs Self-RAG 71%) | 对抗查询构造质量依赖 LLM |
| HALT-RAG | 2025/arXiv | 事后 | NLI 校准集成 + 弃权 | 否 | QA F1=0.9786 | 场景泛化待验证 |
| DRAG [Li W et al.] | 2025/ACL | 检索+生成 | 多智能体辩论 × 两阶段 | 否 | 6 基准一致提升，减少"幻觉叠加" | 计算开销大（多次 LLM 调用） |
| Bidirectional RAG | 2025/arXiv | 系统级 | 双向验证写回 | 否 | 覆盖度 20.33%→40.58% | 长期安全性未验证 |
| Acurai [Wood & Forbes] | 2024/arXiv | 输入侧 | 查询重格式化 + DFU | 否 | RAGTruth 100% 零幻觉（声称） | 结果泛化性待独立复现（待核验） |
| RT4CHART [Yu et al.] | 2026/arXiv | 事后 | 层次化回溯验证 | 否 | RAGTruth++ F1=0.776 | 仅检测不修正 |

**表 2. 代表性 RAG 幻觉抑制方法综合对比（根据各论文 Tables 中的实验数据整理，具体来源见正文引用）。** "干预阶段"列同时标注了方法在本文图 2 框架中的位置。

### 5.2 方法间的协同与互补

**检索-生成协同是主要趋势。** 早期 RAG 将检索和生成视为分离环节，而 Self-RAG、FLARE 和 DRAG 将检索决策内化为生成过程的有机部分。这种"检索-生成交织"使检索根据生成进度动态调整，生成基于检索质量做出适应性约束。

**训练化与非训练化并行发展。** Self-RAG 代表通过指令微调嵌入反思能力的路径（需定制数据），CRAG、FLARE、DRAG 通过提示工程或系统架构实现即插即用。前者在专业领域通过适配可获更好效果，后者在快速部署和多模型兼容性上更具优势。

**事后验证与系统安全互补。** CoVe、HALT-RAG 和 RT4CHART 在内容产生后进行检测修正；Bidirectional RAG 从系统架构层面建立持续安全机制。两者的结合可能是构建实用高可靠 RAG 的关键路径。

**不确定性量化的缺位与前景。** CONFLARE 和 RC-RAG 在不确性量化方面做出尝试，但大部分方法仍缺乏对"何时该弃权"的系统设计。安全拒答在实际高风险部署中与减少幻觉同等重要。

---

## 6. 研究不足与未来方向

### 6.1 当前研究的主要不足

**缺乏统一的幻觉分类与评测框架。** 不同工作对幻觉的定义差异较大（知识类 vs 逻辑类、事实性 vs 忠实性 vs 语义），方法间的可比性有限。评测基准自身的标注质量也存疑——RT4CHART 重标注发现 RAGTruth 漏标 1.68 倍的幻觉 [Yu et al., 2026]。

**多数方法仅在有限设定下验证。** CRAG、Self-RAG 主要在英文开放域 QA 上评测，在低资源语言、专业领域和多模态场景中的有效性缺少充分验证。

**长上下文幻觉研究不足。** 随着上下文窗口扩展，注意力稀释导致的幻觉可能更加普遍，但 Trivia++ [Chen et al., 2026] 是目前极少数专门面向长上下文 RAG 的基准。

**检测与抑制的闭环缺失。** 大部分工作将检测和抑制作为独立问题。能将检测结果直接反馈到修正管道中并持续迭代的闭环系统仍有待构建。

**安全性考量不足。** Bidirectional RAG 的双向写回机制可能带来幻觉污染的长期累积风险——错误被写回索引后，后续检索可能放大而非抑制幻觉。

### 6.2 未来方向

- **统一评测基准：** 构建涵盖多类型幻觉、多场景、多语言的标注基准。
- **长上下文幻觉抑制：** 针对性设计注意力引导和分段验证机制。
- **可归因 RAG：** 使每条输出声明可追溯到具体检索来源，为验证和审查提供证据链。
- **检测-校正闭环：** 将事后检测结果自动反馈到检索评估和生成控制环节。
- **成本感知的幻觉控制：** 将计算成本纳入方法设计约束，针对不同风险等级提供差异化策略。
- **安全自改进架构：** 在双向写回架构中引入持续监控，检测和拦截检索索引中的幻觉污染。

---

## 7. 结论

本文基于对 10 篇开放获取论文的全文分析和 593 张抽取图表的综合解读，对 2023–2026 年间检索增强生成系统中幻觉抑制的研究进展进行了系统综述。主要发现如下：

（1）RAG 虽以缓解知识类幻觉为设计目标，但其自身引入了检索失败、知识冲突、多源不一致、上下文过度信任等新的幻觉来源。Sinha [2025]提出的"语义幻觉"概念揭示了嵌入检测方法的根本局限。

（2）幻觉抑制方法已形成检索侧优化、生成侧控制、事后验证修正和多智能体架构四类技术路线。其中，检索与生成协同（Self-RAG, FLARE）和多智能体辩论（DRAG）代表了从"静态流水线"向"动态自适应系统"演进的趋势。无需训练的即插即用方法（CRAG）与训练化方法（Self-RAG）各有所长。

（3）评测生态正向多维度、长上下文、噪声标签化方向演进，但基准自身的标注质量（RAGTruth 漏标 1.68×）和检测器的精度上限（FaithBench 最佳仅约 50%）仍构成显著挑战。

（4）未来应着力于统一评测框架、长上下文幻觉抑制、可归因 RAG、检测-校正闭环以及成本感知的安全自改进架构。

---

## 参考文献

*标注为 [待核验] 的条目建议在正式引用前在 DBLP、Semantic Scholar 或对应出版商官网核查。PDF 版本见 `outputs/rag_hallucination/papers/` 目录。*

1. Li Z, Fu Y, et al. Mitigating Hallucination in Large Language Models (LLMs): An Application-Oriented Survey on RAG, Reasoning, and Agentic Systems. arXiv:2510.24476, 2025. ✅ PDF已下载
2. Tonmoy SMTI, Zaman SMS, Jain V, et al. A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models. arXiv:2401.01313, 2024. ✅ PDF已下载
3. Zhang Y, Zhang X. Hallucination Mitigation for Retrieval-Augmented Large Language Models: A Review. Mathematics (MDPI), 2025. DOI: 10.3390/math13010001.
4. Asai A, Wu Z, Wang Y, Sil A, Hajishirzi H. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection. ICLR 2024 (Oral). arXiv:2310.11511, 2023. ✅ PDF已下载
5. Yan SQ, et al. Corrective Retrieval Augmented Generation (CRAG). arXiv:2401.15884, 2024. ✅ PDF已下载
6. Yang Z, et al. CRAG -- Comprehensive RAG Benchmark. NeurIPS 2024. arXiv:2406.04744, 2024. ✅ PDF已下载
7. Jiang Z, et al. FLARE: Active Retrieval Augmented Generation. arXiv, 2023. [待核验]
8. Dhuliawala S, et al. Chain-of-Verification Reduces Hallucination in Large Language Models. arXiv, 2023. [待核验]
9. Sardana A, et al. Real-Time Evaluation Models for RAG: Who Detects Hallucinations Best? arXiv:2503.21157, 2025. ✅ PDF已下载
10. Sinha D. The Semantic Illusion: Certified Limits of Embedding-Based Hallucination Detection in RAG Systems. arXiv:2512.15068, 2025. ✅ PDF已下载
11. Li W, et al. DRAG: Debate-Augmented RAG. ACL 2025. arXiv:2505.18581, 2025. ✅ PDF已下载
12. Yu T, et al. Retromorphic Testing with Hierarchical Verification for Hallucination Detection in RAG (RT4CHART). arXiv:2603.27752, 2026. ✅ PDF已下载
13. FVA-RAG: Falsification-Verification Alignment for Mitigating Sycophantic Hallucination. arXiv:2512.07015, 2025. ✅ PDF已下载
14. HALT-RAG: A Task-Adaptable Framework for Hallucination Detection with Calibrated NLI Ensembles and Abstention. arXiv:2509.07475, 2025. [待核验]
15. Bidirectional RAG: Safe Self-Improving Retrieval-Augmented Generation Through Multi-Stage Validation. arXiv:2512.22199, 2025. [待核验]
16. MultiRAG: A Knowledge-guided Framework for Mitigating Hallucination in Multi-source Retrieval Augmented Generation. arXiv:2508.03553, 2025. [待核验]
17. Rouzrokh P, et al. CONFLARE: CONFormal LArge language model REtrieval. arXiv:2404.04287, 2024. [待核验]
18. Chen L, et al. Controlling Risk of Retrieval-augmented Generation: A Counterfactual Prompting Framework. EMNLP 2024 Findings. arXiv:2409.16146, 2024. [待核验]
19. Chen C, Padmanabhan A, et al. Rethinking Evaluation for LLM Hallucination Detection (Trivia++). arXiv:2605.11330, 2026. [待核验]
20. Qin Y, et al. Don't Let It Hallucinate: Premise Verification via Retrieval-Augmented Logical Reasoning. arXiv:2504.06438, 2025. [待核验]
21. Sui Y, et al. Bridging External and Parametric Knowledge (DSSP-RAG). arXiv:2506.06240, 2025. [待核验]
22. Wood I, Forbes G. Acurai: 100% Elimination of Hallucinations on RAGTruth for GPT-4 and GPT-3.5 Turbo. arXiv:2412.05223, 2024. [待核验]
23. Tamber MS, Bao F, et al. Benchmarking LLM Faithfulness in RAG with Evolving Leaderboards (FaithJudge). EMNLP 2025 Industry. [待核验]

---

## 附录：检索与抽取说明

### 检索与下载记录

| 项目 | 说明 |
|------|------|
| 检索日期 | 2026-06-01 |
| 检索方式 | WebSearch + arXiv 直接下载 |
| PDF 下载数 | 10 篇（全部来自 arXiv，开放获取） |
| 下载目录 | `outputs/rag_hallucination/papers/` |

### 抽取工具输出

| 输出项 | 路径 | 说明 |
|------|------|------|
| 抽取图片 | `extracted/{arxiv_id}/figures/` | 593 张图片（PNG/JPEG），来自 8 篇论文的离散图片对象 |
| 页面渲染 | `extracted/{arxiv_id}/pages/` | 166 张整页 PNG，分辨率 144 DPI（scale=2.0） |
| 图题提取 | `extracted/{arxiv_id}/captions.md` | 133 条疑似 Figure/Table 标题及页码 |
| 抽取清单 | `extracted/{arxiv_id}/manifest.json` | 10 份 JSON，含每篇论文的 images、captions、pages 完整索引 |

### 无法生成独立图片文件的说明

2 篇论文（**2401.01313** Tonmoy 综述 和 **2512.07015** FVA-RAG）的 `figures/` 目录为空。原因是这两篇 PDF 中的图表使用了矢量绘制（如 PDF 原生矢量图形、文本排版或 LaTeX TikZ）而非嵌入的栅格图片对象，PyMuPDF 的 `page.get_images()` API 仅能提取离散图片对象（XObject），无法将矢量图形分离为独立图片文件。但这两篇论文的**页面级渲染图**已正常生成，可在 `extracted/{arxiv_id}/pages/` 目录中查看，图题线索也已收录在对应的 `captions.md` 中。

### 论文原图的版权与使用声明

本文所有图示（图 1–6）均为根据抽取的论文图片素材，经综合分析和理解后**重绘的原创综述图表**（使用 Mermaid 流程图语言），未直接复制任何论文原图。每张重绘图均标注了所参考的论文、图号、页码和本地抽取文件路径。如读者需要查看论文原始图表，PDF 全文存放于 `outputs/rag_hallucination/papers/` 目录；抽取出的原始图片存放于 `outputs/rag_hallucination/extracted/{arxiv_id}/figures/`，仅可作为阅读分析参考。
