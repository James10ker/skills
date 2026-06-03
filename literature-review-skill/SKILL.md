---
name: literature-review-skill
description: "论文综述撰写全流程：明确综述范围与研究问题、扫描本地资料或在无本地材料时主动联网检索论文、筛选文献、提取/重绘论文图表、主动生成综述图表、构建主题脉络、撰写结构化综述、维护引用与证据链、迭代修订与自检。| Literature review planning, web literature discovery, synthesis, figure/table extraction and generation, drafting, citation-grounded revision, and quality self-check."
version: "0.3.2"
user-invocable: true
argument-hint: "[可选：研究主题、学科方向、目标期刊/课程要求、文献目录路径]"
allowed-tools: Read, Write, Edit, Grep, Glob, WebSearch, Bash
---

# 论文综述撰写 Skill

本技能覆盖 **选题澄清** -> **资料扫描或联网自搜** -> **文献检索与筛选** -> **图表提取/重绘/生成** -> **研究脉络归纳** -> **综述成稿** -> **自检修订** 的完整流程。分步指令位于 `prompts/`；执行每一步前先读取对应文件。

默认交付物是 **文献综述正文或可直接进入正文的综述草稿**，不是研究计划、开题报告或写作方案。只有用户明确要求“研究计划、开题、proposal、写作计划、只要提纲/检索策略”时，才停留在计划/提纲层面。

## 触发条件

在用户提到以下任务时启用：

- 论文综述、文献综述、研究现状、国内外研究现状、相关工作、survey、review、systematic review、scoping review、narrative review
- 没有现成论文材料，希望 Agent 自己联网找论文、筛选文献并写综述
- 对一批论文/PDF/Word/PPT/笔记进行归纳、比较、分类、写成综述
- 从论文 PDF 中提取图表线索、整理文献对比表、重绘综述图、为文章主动补充合理图表
- 补充、重写或润色已有综述章节，并要求保留引用、逻辑和证据链

## 产出原则

- 默认使用用户语言；未指定时中文写作，保留英文术语的必要原文。
- 不编造文献、作者、年份、DOI、页码或实验结论；无法确认的内容标记为“待核验”。
- 区分事实、论文观点与作者综合判断；避免把单篇论文结论泛化成领域共识。
- 所有关键判断应能回溯到具体文献或用户提供材料。
- 主动为综述规划合理图表；默认使用原创图示、重绘图或文献矩阵，不直接复制受版权保护的论文原图。
- 若用户明确要求原图必须出现，则采用“原图 + 重绘图”成对呈现：原图必须标明论文来源、原始图号/页码、URL/DOI 和版权/许可提示；重绘图必须说明“根据原图改绘/根据多篇文献整理”。
- 若用户要求交付文件，默认可交付 `{主题标识}_{YYYYMMDDHHmmss}.md` 与同名 `.docx`。若用户说“不要 md / 不要 Markdown / 只要 Word”，则 Markdown 只作为内部中间稿，最终只交付 `.docx`。

## 工具与资料处理

| 任务 | 建议方式 |
|------|----------|
| 加载分步指令 | `Read` -> `prompts/*.md`，按下方映射执行 |
| 扫描本地论文与资料 | 先列目录，再按题名、摘要、引言、方法、实验、结论、参考文献精读 |
| 无本地材料时联网找论文 | 读 `prompts/literature_search.md`；用 WebSearch 检索论文页、预印本、数据库摘要页、综述和基准论文；记录 URL/DOI/可访问性 |
| Word 转 Markdown | `python3 tools/docx_to_md.py --input {path}.docx --output {dir}/{name}.md` |
| PowerPoint 转 Markdown | `python3 tools/pptx_to_md.py --input {path}.pptx --output {dir}/{name}.md` |
| Markdown 转 Word | `python3 tools/md_to_docx.py --input {file}.md --output {file}.docx` |
| 非 Markdown 交付 | 用户要求不要 Markdown 时，先内部生成临时 `.md`，再转为 `.docx`；对话中只交付 `.docx` 路径 |
| 图示 | 可用 fenced `mermaid` 表示分类框架、研究路线、时间线或机制图；需要 Word 交付时用 `tools/mermaid_render.py` |
| PDF 图表提取 | 若用户要求爬取/提取论文图表，先定位开放获取 PDF，下载到 `outputs/{主题}/papers/`，再运行 `python3 tools/pdf_extract_figures.py --input {paper}.pdf --output-dir outputs/{主题}/extracted/{paper_stem}`；可加 `--render-pages` 输出整页 PNG |
| 综述图表生成 | 先读 `prompts/figure_table_handling.md`；优先生成 Mermaid 图、Markdown 对比表、matplotlib 统计图或“根据文献整理/改绘”的原创图 |
| 外部检索 | 优先使用权威数据库或搜索入口；可结合 WebSearch 查询 Google Scholar、Semantic Scholar、PubMed、IEEE Xplore、ACM DL、arXiv、CNKI 等公开信息 |

## Prompt 文件映射

| 步骤 | 文件 | 用途 |
|------|------|------|
| Step 1 | `prompts/intake.md` | 明确主题、范围、综述类型、篇幅、引用格式和交付形式 |
| Step 2 | `prompts/project_scan.md` | 扫描用户提供的论文、笔记、课程材料、代码/实验资料 |
| Step 3 | `prompts/research_question_analyzer.md` | 提炼研究问题、分析维度、分类框架和综述主线 |
| Step 4 | `prompts/literature_search.md` | 检索、筛选、去重、记录文献信息和证据强度 |
| Step 5 | `prompts/figure_table_handling.md` | 提取论文图表线索、规划原创图表、整理文献矩阵与重绘图 |
| Step 6 | `prompts/outline_preview.md` | 成稿前给出提纲、文献矩阵、图表计划和论证路线预览 |
| Step 7 | `prompts/review_builder.md` + `prompts/style_reference.md` | 撰写综述正文、引用、图表和结论 |
| Step 8 | `prompts/review_self_check.md` | 内部自检：覆盖度、引用、逻辑、重复、学术表达、图表必要性 |
| 迭代 | `prompts/iteration_context.md` | 判断是在已有综述上增补、删改、重构还是纠错 |
| 迭代 | `prompts/merger.md` | 合并新增文献、材料或用户意见 |
| 迭代 | `prompts/correction_handler.md` | 纠正文献事实、引用、观点归属、结构或风格问题 |

## 主流程

1. `Read prompts/intake.md`，确认任务边界；信息不足时只问最关键的问题。
2. `Read prompts/project_scan.md`，扫描用户提供材料；Office 文件先转换为 Markdown。若用户没有提供材料或目录为空，不要停止，转入 `literature_search.md` 的联网自搜模式。
3. `Read prompts/research_question_analyzer.md`，形成研究问题、分析维度和初步分类。
4. `Read prompts/literature_search.md`，补充检索并筛选文献；记录纳入/排除理由。
5. `Read prompts/figure_table_handling.md`，为正文主动规划图表；若用户要求爬取/提取图表，必须尝试定位开放获取 PDF、下载落盘并运行 `pdf_extract_figures.py`，最终优先重绘或生成原创综述图表。
6. `Read prompts/outline_preview.md`，仅在需要用户确认范围或用户明确要求“先给提纲/检索策略”时输出预览；不要把预览命名为研究计划。
7. `Read prompts/review_builder.md` 与 `prompts/style_reference.md`，撰写正文并按要求落盘；当用户说“写综述/生成综述/撰写研究现状/related work”时，必须进入本步，而不是只交付计划。
8. `Read prompts/review_self_check.md`，内部自检后修订；不要把自检清单写进正文。

## 迭代模式

当用户在已有综述基础上要求“补几篇文献、改结构、润色、降重、修正引用、补国内外现状、重写相关工作”等，默认进入迭代模式：

- 新增材料或扩展章节：读 `iteration_context.md` -> `merger.md`
- 指出错误、引用不准、观点归属不清：读 `iteration_context.md` -> `correction_handler.md`
- 交付文件时另存新版本，不覆盖旧稿，文件名使用 `{主题标识}_{YYYYMMDDHHmmss}.md` / `.docx`

## Agent 自检清单

```
□ 已读取本轮对应 prompt
□ 用户要求写综述时，交付的是综述正文/综述草稿，而不是研究计划或开题方案
□ 未编造不存在的文献、作者、年份、DOI、页码或结论
□ 每个关键论断可追溯到文献或用户材料
□ 无本地材料时，已主动联网检索并保留来源 URL/DOI/访问日期；不可核验条目标为待核验
□ 已主动判断是否需要图/表；保留了必要的分类图、路线图、时间线、对比表或研究空白表
□ 用户要求爬取/提取论文图表时，已尝试下载开放获取 PDF 并运行 `tools/pdf_extract_figures.py`；若未生成图片文件，已明确说明原因
□ 未默认复制论文原图；若用户要求原图必须出现，已将原图与重绘图成对放置，并完整标注来源、原始图号/页码、URL/DOI 与版权许可提示
□ 综述不是论文摘要堆叠，而是按问题、方法、证据和争议综合
□ 已说明检索范围、筛选标准和残余不确定性
□ 引用格式与用户要求一致；不确定引用已标记待核验
□ 用户要求不要 Markdown 时，最终交付为 `.docx`；`.md` 仅作为内部中间稿，不作为主交付物
□ 若交付文件，已使用时间戳新文件名，未覆盖旧稿
```
