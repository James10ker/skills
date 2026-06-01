# 论文综述撰写 Skill

从论文、笔记、旧稿和检索结果出发，辅助完成文献综述的选题澄清、资料扫描、文献筛选、研究脉络归纳、正文撰写和迭代修订。默认产出文献综述正文或综述草稿，不产出研究计划，除非用户明确要求。

## 能力

| 能力 | 说明 |
|------|------|
| 任务澄清 | 明确综述主题、类型、范围、篇幅、引用格式和交付形式 |
| 资料扫描 | 读取本地论文、Word、PPT、笔记、BibTeX、旧稿，整理文献矩阵 |
| 文献检索 | 设计关键词，补充检索，记录纳入/排除理由和待核验项 |
| 框架构建 | 提炼研究问题、分类维度、方法谱系、争议和未来方向 |
| 综述成稿 | 按“观点 -> 证据 -> 综合判断”写作，避免论文摘要堆叠 |
| 引用管理 | 保留引用证据链，不编造作者、年份、DOI、页码或结论 |
| 迭代修订 | 在已有综述上合并新文献、纠错、改结构、润色或重写 |

## 安装

把本目录放到 Agent Skills 可发现的位置，并确保 `SKILL.md` 位于目录根级。

示例：

```bash
mkdir -p .claude/skills
cp -a literature-review-skill .claude/skills/literature-review-skill
```

基础依赖用于 Office 转 Markdown、Markdown 转 Word：

```bash
pip install -r requirements.txt
```

如需把 Mermaid 图渲染进 Word，在 `tools/` 下安装 Node 依赖：

```bash
cd tools
npm install
```

## 使用

在 Agent 中直接描述任务，例如：

- “帮我写一篇大模型幻觉检测的文献综述正文”
- “扫描这个文件夹里的论文，整理研究现状和未来方向，并生成综述正文”
- “基于已有综述补充 2024-2026 年的新文献”
- “把 related work 改成更像顶会论文的写法，保留引用”

建议同时提供：

- 研究主题或暂定题目
- 目标用途：课程论文、毕业论文、投稿论文、开题报告、基金申请等
- 篇幅、语言、引用格式
- 本地资料路径或已有稿件路径

## 项目结构

```text
literature-review-skill/
├── SKILL.md
├── prompts/
│   ├── intake.md
│   ├── project_scan.md
│   ├── research_question_analyzer.md
│   ├── literature_search.md
│   ├── outline_preview.md
│   ├── review_builder.md
│   ├── review_self_check.md
│   ├── iteration_context.md
│   ├── merger.md
│   ├── correction_handler.md
│   └── style_reference.md
├── tools/
│   ├── docx_to_md.py
│   ├── pptx_to_md.py
│   ├── md_to_docx.py
│   └── mermaid_render.py
└── requirements.txt
```

## 交付约定

默认输出到：

`outputs/{主题标识}/{主题标识}_{YYYYMMDDHHmmss}.md`

需要 Word 时生成同名 `.docx`。除非用户明确要求覆盖，否则每轮修订都另存新版本。
