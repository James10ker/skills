# Tools

本目录保留论文综述写作中常用的格式转换和图示渲染工具。

## Office 转 Markdown

```bash
python3 tools/docx_to_md.py --input path/to/file.docx --output path/to/file.md
python3 tools/pptx_to_md.py --input path/to/file.pptx --output path/to/file.md
```

用于在扫描资料前提取 Word / PowerPoint 内容。图片默认导出到同级媒体目录。

## Markdown 转 Word

```bash
python3 tools/md_to_docx.py --input path/to/review.md --output path/to/review.docx
```

用于把最终综述交付为可继续修订的 `.docx`。

## Mermaid 渲染

```bash
python3 tools/mermaid_render.py -i path/to/review.md -o path/to/review_rendered.md
```

将 Markdown 中的 fenced `mermaid` 图渲染为 PNG，便于嵌入 Word。适合分类框架图、研究路线图、方法谱系图和时间线。

## 修订记录

`iteration_dialog_log.py` 可作为通用追加日志工具使用。论文综述场景建议日志名为：

`综述修订记录.md`
