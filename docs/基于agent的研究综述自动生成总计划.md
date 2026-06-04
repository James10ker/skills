# 基于 Agent 的研究综述自动生成计划书

> 本文档根据 `docs/基于agent的研究综述自动生成计划书.docx` 与用户补充方向整理。  
> 当前方向：不做论文图表内容分析，只做图表合成；按照参考综述论文的数据来源、研究问题和图表类型，一比一合成最终综述，并与参考综述进行效果对比。

## 1. 研究目标

通过智能体调用的方式，自动生成某一研究领域的研究综述。

用户仅需要给出研究主题、研究问题、文献时间与期刊范围等，即可调用大模型自动生成综述报告。

## 2. 本文贡献

1. 提供一种自动化生成的方法。用户仅需要给出研究的主题、研究的问题、文献时间与期刊范围等，即可调用大模型自动生成综述报告。

2. 提供常见的论文图 skill 库。用户输入响应的数据，即可得到多种形态的数据变化图。

3. 与多组文献综述文章进行对比，验证生成效果良好。

## 3. 参考综述

本计划参照以下综述论文生成报告：

**Two Decades of Artificial Intelligence in Education: Contributors, Collaborations, Research Topics, Challenges, and Future Directions**

该参考综述围绕 AIEd 领域，对 2000–2019 年文献进行分析，并回答以下五个研究问题。

## 4. 文献来源

按照参考综述论文的文献来源进行检索。参考综述使用的数据来源包括：

1. **Web of Science (WoS)**
2. **Scopus**
3. **Education Resources Information Center (ERIC)**
4. **International Conference on Artificial Intelligence in Education (ICAIED)**
5. **International Journal of Artificial Intelligence in Education (IJAIED)**

因此，本项目后续也应优先按照以上来源查找文章。

## 5. 文献检索范围

参考综述的检索范围为：

- 时间范围：2000–2019
- 研究领域：Artificial Intelligence in Education (AIEd)
- 文献类型：研究文章与会议论文
- 语言：英文

参考综述使用两类检索词：

### 5.1 AI 相关检索词

- artificial intelligence
- machine intelligence
- intelligent support
- intelligent virtual reality
- chat bot*
- machine learning
- automated tutor*
- personal tutor*
- intelligent agent*
- expert system*
- neural network*
- natural language processing
- chatbot*
- intelligent system*
- intelligent tutor*

### 5.2 教育相关检索词

- education
- college*
- undergrad*
- graduate
- postgrad*
- K-12
- kindergarten*
- corporate training*
- professional training*
- primary school*
- middle school*
- high school*
- elementary school*
- teaching
- learning

## 6. 研究问题

以下问题由用户指定。参考综述中的研究问题为：

### RQ1

What were the number of AIEd articles published from 2000 to 2019?

### RQ2

What were the top publication sources, countries/regions, and institutions?

### RQ3

What was the nature of collaboration among countries and institutions?

### RQ4

What were the most investigated research topics?

### RQ5

How did the intensity of research interest in these topics change?

## 7. 核心任务

### 7.1 文章爬取与文章筛选

按照参考综述的文献来源进行文章爬取与筛选。

处理流程：

1. 从 WoS、Scopus、ERIC 检索候选文献。
2. 补充检索 ICAIED 与 IJAIED。
3. 对检索结果进行去重。
4. 对文章进行筛选。
5. 得到可用于生成综述的文献集合。

### 7.2 回答研究问题

围绕用户指定的 RQ 逐一回答。

回答内容应与参考综述的问题结构保持一致：

- RQ1：回答年度发文数量变化。
- RQ2：回答主要发表来源、国家/地区和机构。
- RQ3：回答国家和机构之间的合作情况。
- RQ4：回答主要研究主题。
- RQ5：回答主题研究兴趣随时间的变化。

### 7.3 图表合成

当前方向是不做图表内容分析，只做图表合成。

图表类型按照计划书要求和参考综述中的图表形式进行生成：

1. 类型一：流程图或者思维导图生成
2. 类型二：趋势图：图 3
3. 类型三：关系图：图 7
4. 类型四：饼状图：图 11

图表生成目标：

- 依据文章筛选和统计结果生成对应图表。
- 图表服务于最终综述报告。
- 不对原论文图表内容进行额外分析。

### 7.4 主题分析

完成研究主题分析。

该部分用于回答 RQ4 与 RQ5：

- RQ4：最常被研究的主题是什么？
- RQ5：这些主题的研究兴趣强度如何变化？

### 7.5 文献引用标注

最终综述报告中需要完成文献引用标注。

要求：

- 关键结论应标注文献来源。
- 引用应服务于研究问题回答。
- 与参考综述进行对比时，应保留引用依据。

## 8. 最终综述合成

最终目标是按照参考综述的结构和问题设置，一比一合成一篇新的研究综述。

合成要求：

1. 使用与参考综述相同或对应的文献来源。
2. 使用与参考综述一致的 RQ 结构。
3. 生成对应类型的图表。
4. 完成主题分析。
5. 完成引用标注。
6. 形成最终综述报告。

## 9. 效果对比

最终需要将自动合成的综述与参考综述进行对比。

对比目标：

- 检查是否回答了参考综述中的 RQ。
- 检查图表类型是否对应。
- 检查主题分析是否覆盖。
- 检查文献引用是否标注。
- 检查自动合成综述的整体效果。

该对比用于验证“基于 Agent 的研究综述自动生成”方法的生成效果。
