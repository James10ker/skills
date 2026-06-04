# 参考综述复现式生成

目标：按照一篇给定参考综述的数据来源、研究问题和图表类型，合成一篇新的研究综述，并与参考综述进行效果对比。

本流程不做论文图表内容分析；不要求分析参考论文原图的视觉细节、颜色、布局或节点位置。只识别参考综述需要哪些数据、回答哪些 RQ、使用哪些图表类型，然后用本次检索/筛选得到的数据生成对应综述。

## 默认参考范式

若用户提到“按计划书”“按那篇 AIEd 综述”“Two Decades of Artificial Intelligence in Education”，采用以下参考范式：

- 参考综述：Two Decades of Artificial Intelligence in Education: Contributors, Collaborations, Research Topics, Challenges, and Future Directions
- 领域：Artificial Intelligence in Education (AIEd)
- 时间范围：2000-2019
- 文献类型：英文研究文章与会议论文
- 数据来源：Web of Science (WoS)、Scopus、ERIC、ICAIED、IJAIED

## 参考综述研究问题

- RQ1: What were the number of AIEd articles published from 2000 to 2019?
- RQ2: What were the top publication sources, countries/regions, and institutions?
- RQ3: What was the nature of collaboration among countries and institutions?
- RQ4: What were the most investigated research topics?
- RQ5: How did the intensity of research interest in these topics change?

## 检索来源复现

优先按参考综述来源检索：

1. Web of Science (WoS)
2. Scopus
3. Education Resources Information Center (ERIC)
4. International Conference on Artificial Intelligence in Education (ICAIED)
5. International Journal of Artificial Intelligence in Education (IJAIED)

如果当前环境无法访问 WoS、Scopus 或 ERIC，必须明确写出限制，并使用可访问来源近似复现，例如公开题录、Google Scholar、Semantic Scholar、Crossref、OpenAlex、DBLP、ERIC 公开页面、期刊/会议官网。不要声称已经访问了不可访问数据库。

## 检索词复现

AI 相关检索词：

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

教育相关检索词：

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

## 合成流程

1. 按参考综述来源和检索词收集候选文献。
2. 对候选文献去重。
3. 按主题相关性筛选文献。
4. 建立文献元数据表：题名、作者、年份、来源、国家/地区、机构、关键词、摘要、URL/DOI。
5. 按 RQ1-RQ5 统计或归纳数据。
6. 生成与参考综述对应的图表类型。
7. 按参考综述的问题结构合成最终综述。
8. 输出“合成效果对比”，说明自动合成稿与参考综述在 RQ 覆盖、图表类型、主题分析、引用标注上的对应关系。

## 输出要求

最终综述至少包含：

- 数据来源与检索策略
- 文献筛选说明
- RQ1-RQ5 的逐项回答
- 对应图表
- 主题分析
- 文献引用标注
- 与参考综述的效果对比

如果某些数据无法获得，例如机构、国家、合作关系，必须标注“数据不足/待核验”，不能编造。
