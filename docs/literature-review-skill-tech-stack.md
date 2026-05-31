# literature-review-skill 技术栈拆解

> 从底层依赖到顶层编排：逐层拆解本项目使用的所有技术。

---

## 总览图

```
┌────────────────────────────────────────────────────────────────┐
│                      Agent Skills 协议层                        │
│  YAML frontmatter 元数据 · allowed-tools 权限声明 · argument-hint│
├────────────────────────────────────────────────────────────────┤
│                    SKILL.md 编排层（纯 Markdown）                 │
│  触发条件 · 工具映射表 · 步骤→prompt 引用表 · 主流程 · 检查清单  │
├────────────────────────────────────────────────────────────────┤
│               prompts/ 指令层（10 个 Markdown 文件）              │
│  分步 Prompt 模板 · 执行门禁 · 禁止条款 · 输出格式约束            │
├────────────────────────────────────────────────────────────────┤
│                      AI Agent 运行时                            │
│  Claude / GPT-4o 等大语言模型 —— 读取 prompt，调用工具，生成文本  │
├────────────────────────────────────────────────────────────────┤
│                     tools/ 工具层（多语言混合）                    │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐ │
│  │ Python 3.9+  │  │  Node.js (≥18)│  │ Agent 内置能力          │ │
│  │ mammoth      │  │  @mermaid-js │  │ WebSearch 联网检索     │ │
│  │ python-docx   │  │  puppeteer   │  │ Read/Write 文件读写     │ │
│  │ python-pptx   │  │  mmdc CLI    │  │ Grep/Glob 文件搜索     │ │
│  │ matplotlib    │  │  (mmdc)      │  │ Bash 命令执行          │ │
│  └──────────────┘  └──────────────┘  └───────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

---

## 分层拆解

### 第一层：Agent Skills 协议（元数据标准）

| 技术 | 说明 | 在本项目中的用途 |
|------|------|-----------------|
| **YAML frontmatter** | SKILL.md 文件头部的 `--- ... ---` 块，结构化元数据 | 声明技能名称、版本号 (`0.1.0`)、触发条件、参数提示、允许的 Agent 工具列表 |
| **AgentSkills 规范** | 定义 skill 目录结构、加载规则、权限声明的开放标准 | 让本项目可以被 Claude Code、Cursor、OpenClaw 等多个宿主自动发现和加载 |
| **allowed-tools** | 在白名单中声明 `Read, Write, Edit, Grep, Glob, WebSearch, Bash` | 限制 Agent 可以调用哪些基础工具，既保障功能又限制风险 |

**文件证据** — `SKILL.md` 头部：
```yaml
name: literature-review-skill
version: "0.1.0"
user-invocable: true
argument-hint: "[可选：研究主题、学科方向、目标期刊/课程要求、文献目录路径]"
allowed-tools: Read, Write, Edit, Grep, Glob, WebSearch, Bash
```

**扩展接口文件** — `agents/openai.yaml`：
```yaml
interface:
  display_name: "论文综述撰写"
  default_prompt: "Use $literature-review-skill to scan my papers..."
policy:
  allow_implicit_invocation: true
```
这是一个面向 OpenAI 兼容宿主（如 OpenClaw）的额外声明文件，允许该宿主在对话中自动触发技能。

---

### 第二层：SKILL.md（编排中枢）

**纯 Markdown，零依赖。** 这是技能的「总控制器」，包含：

| 区块 | 内容 |
|------|------|
| YAML 元数据 | 技能名、版本、权限 |
| 触发条件 | 14 个触发词/场景（论文综述、文献综述、survey、review、systematic review...） |
| 产出原则 | 语言规则、防编造规则、文件命名规则 |
| 工具映射表 | 任务 → 建议方式（如「Word→MD」→ `python3 tools/docx_to_md.py`） |
| Prompt 映射表 | 步骤 → 文件 → 用途（10 个 prompts 的索引） |
| 主流程 | 7 步执行顺序 + 迭代模式 |
| Agent 自检清单 | 8 条交付前自检项 |

**技术要点**：SKILL.md 本身不使用任何代码逻辑，全部通过自然语言 + Markdown 表格来编排。Agent 读到这些指令后，自己决定调用哪些工具、按什么顺序执行。

---

### 第三层：prompts/（指令层）

**10 个 Markdown 文件，纯文本，零运行时依赖。**

#### 3.1 分步指令文件

| 文件 | 对应步骤 | 技术特点 |
|------|---------|---------|
| `intake.md` | Step 1 边界收敛 | 结构化提问模板（主题/类型/范围/篇幅/材料路径） |
| `project_scan.md` | Step 2 资料扫描 | 四级优先级扫描规则 + Office 预转换指令 + 文献矩阵字段定义 |
| `research_question_analyzer.md` | Step 3 研究问题 | 6 个分析维度定义 + 组织规则（反堆叠） |
| `literature_search.md` | Step 4 文献检索 | 检索策略（关键词/滚雪球/权威库）+ 筛选标准 + 检索记录格式 |
| `outline_preview.md` | Step 5 提纲预览 | 6 项预览内容定义 + 风险提示模板 |
| `review_builder.md` | Step 6 正文撰写 | 7 段推荐结构 + 写作方法（观点→证据→综合）+ 落盘规范 |
| `style_reference.md` | Step 6 体例参考 | 引用格式选择规则 + 表格类型建议 + mermaid 示例 |
| `review_self_check.md` | Step 7 自检 | 10 项检查项 + 「直接修订正文」约束 |
| `iteration_context.md` | 迭代入口 | 意图→路由映射表 + 版本规则 |
| `merger.md` | 新增合并 | 5 步执行步骤（读旧稿→判断归属→更新矩阵→合并→输出摘要） |
| `correction_handler.md` | 纠错重写 | 4 级纠错优先级（事实>归属>逻辑>表达） |

#### 3.2 跨文件传递的核心数据结构：文献矩阵

prompts 之间传递数据的格式——一张每行代表一篇文献的表：

```
作者 | 年份 | 题名 | 来源 | DOI | 研究问题 | 方法 | 发现 | 局限 | 与主题关系 | 可用位置
```

从 Step 2 初始化，Step 3 用于分配章节，Step 4 追加新行，Step 6 以此为基础写作。

---

### 第四层：AI Agent 运行时

这是项目的**计算核心**。不是本项目自带的，而是由宿主平台提供。

| 组件 | 说明 | 在本项目中的角色 |
|------|------|-----------------|
| **大语言模型** | Claude 4.x / GPT-4o 等 | 读取 prompts，推理，生成综述文本 |
| **工具调用能力** | Agent 的 function calling | 执行 Read/Write/Bash/WebSearch 等操作 |
| **上下文管理** | 对话窗口 | Agent 每次 Read 一个 prompt 文件，避免溢出 |

---

### 第五层：tools/（可执行脚本层）

**混合技术栈：Python 3.9+ + Node.js ≥18。**

#### 5.1 Python 生态

```bash
pip install -r requirements.txt
```

| 库 | 版本要求 | 用途 | 被哪些脚本依赖 |
|----|---------|------|---------------|
| **python-docx** | ≥1.1.0 | 创建/编辑 Word `.docx` 文件，控制字体/段落/图片/标题样式 | `md_to_docx.py` |
| **mammoth** | ≥1.6.0 | 将 Word `.docx` 转换为 Markdown + 抽取内嵌图片 | `docx_to_md.py` |
| **python-pptx** | ≥0.6.21 | 读取 PowerPoint `.pptx`，提取文本/表格/图片/备注 | `pptx_to_md.py` |
| **matplotlib** | ≥3.8.0 | 将 LaTeX 公式渲染为 PNG 图片（使用内置 mathtext 引擎） | `math_render.py` |

**Python 标准库依赖**（无需 `pip install`）：
- `argparse`：所有脚本的命令行参数解析
- `re`：Markdown 语法正则匹配（标题/列表/表格/图片/公式/HTML 注释）
- `pathlib.Path`：跨平台文件路径处理
- `subprocess`：调用外部命令（mmdc）
- `tempfile`：mermaid 临时文件管理
- `sys`：stdout/stderr 输出控制
- `shutil`：查找可执行文件路径

#### 5.2 Node.js 生态

```bash
cd tools && npm install
```

| 包 | 版本要求 | 用途 | 被谁依赖 |
|----|---------|------|---------|
| **@mermaid-js/mermaid-cli** | ^11.4.0 | Mermaid → PNG 的命令行工具（mmdc），通过 Puppeteer 驱动 Chromium 渲染 SVG 后导出位图 | `mermaid_render.py` |
| **puppeteer** | ^23.1.1 | 无头 Chromium 浏览器，供 mmdc 使用。23+ 版本需要单独安装 Chrome shell | 上述 mermaid-cli 的 peer dependency |

**mmdc 查找顺序**（由 `mermaid_render.py` 实现）：
```
1. tools/node_modules/.bin/mmdc     ← npm install 后本地优先级最高
2. PATH 上的 mmdc                   ← 全局安装的 mmdc
3. npx -y @mermaid-js/mermaid-cli mmdc ← 临时拉取（首次较慢）
```

#### 5.3 每个脚本的技术画像

##### `docx_to_md.py` — Word → Markdown 转换器

```
输入：.docx 二进制文件
  │
  ▼ mammoth（Python 库）
  │  解析 OOXML (Office Open XML) 格式
  │  提取段落、标题、列表、图片
  │  图片写入 {name}_media/ 子目录
  │
  ▼ argparse + pathlib
  │  命令行：-i input.docx -o output.md --media-dir ...
  │
  ▼ 输出：Markdown 文本 + 图片文件
```

**核心依赖链**：`mammoth` 库内部解析 OOXML → AST → Markdown 字符串 + 二进制图片提取。

**局限性**：只支持 `.docx`（OOXML），不支持旧版 `.doc`；mammoth 的 Markdown 输出已被标记为 deprecated，但用于扫描够用。

---

##### `pptx_to_md.py` — PowerPoint → Markdown 转换器

```
输入：.pptx / .ppsx 二进制文件
  │
  ▼ python-pptx（Python 库）
  │  解析 OOXML Presentation 格式
  │  遍历每张幻灯片 → shape 列表
  │  提取：文本框、表格、PICTURE 形状（内嵌图）
  │  图片写入 {name}_media/
  │
  ▼ 每页输出：
  │  ## 第 N 页
  │  [文本内容]
  │  [表格 → 管道表]
  │  ![](media/slide03_img0001.png)
  │  **备注**：...
  │
  ▼ 输出：Markdown 文本 + 图片文件
```

**核心依赖链**：`python-pptx` 解析 OOXML Presentation → Slide → Shape 遍历 → 文本/表格/图片提取。

**局限性**：不处理 SmartArt、图表、OLE 嵌入对象；旧版 `.ppt` 不支持。

---

##### `md_to_docx.py` — Markdown → Word 转换器

```
输入：Markdown 文本
  │
  ▼ 解析器（纯 Python，手动实现，约 1000 行）
  │
  │  逐行扫描：
  │  ├── #~###### → 正则匹配 → 映射 Word 标题 1-9
  │  ├── 段落 → 宋体 10.5pt，**粗体**/`代码` 混排
  │  ├── -/*/+ 列表 → 项目符号列表
  │  ├── 1. 列表 → 编号列表
  │  ├── ``` ``` → Consolas 等宽代码块
  │  ├── |...| 表格 → Table Grid（带竖线保护解析器）
  │  ├── > 引用 → 左缩进
  │  ├── --- → 浅色分隔线
  │  ├── ![](...) → 读取像素尺寸 → 等比缩放嵌入
  │  ├── <!-- ![图示](...) --> → 解析注释嵌入 PNG
  │  ├── $/$$/\(/\[...\] → math_render → PNG
  │  └── 连续非空行各自成段（避免「（1）（2）」被拼成一段）
  │
  ▼ python-docx
  │  创建 Document 对象
  │  写入标题/段落/表格/图片
  │  设置字体（宋体/黑体/Consolas）和字号
  │
  ▼ 输出：.docx 文件
```

**图片等比缩放算法**：

```python
# 输入：PNG 像素尺寸
# 约束：最大宽度 5.5"，最大高度 8.2"
# 策略：先按宽度优先 → 若高度超上限则改为高度优先

aw = 5.5 英寸
ah = aw × (px_h / px_w)      # 按宽优先计算高度
if ah > 8.2:                 # 如果太高
    ah = 8.2                  # 改为按高优先
    aw = ah × (px_w / px_h)   # 重新算宽度
```

**公式图固定高度**：所有公式图统一按 0.17 英寸高度嵌入，保证全文公式视觉字号一致。

---

##### `mermaid_render.py` — 图示渲染 + 定稿流水线

```
输入：Markdown 草稿（含 mermaid 围栏 + LaTeX 公式）
  │
  ├── Phase 1: 公式渲染（默认启用）
  │   import math_render
  │   render_markdown_math(md_text, out_md_path, assets_rel="math_figures")
  │   → LaTeX $/$$/\(/\[...\] → matplotlib mathtext → PNG
  │   → 保留 LaTeX 原文，追加 <!-- ![公式](path) --> 注释
  │
  ├── Phase 2: mermaid 渲染
  │   逐块扫描 ```mermaid ... ```
  │   ├── 已渲染过的（围栏后已有图示注释）→ 跳过
  │   ├── 新块：
  │   │   写入临时 .mmd 文件
  │   │   调用 mmdc：mmdc -i tmp.mmd -o fig_001.png -b white -s 2 -w 1400 -H 1050
  │   │   ├── 成功 → 保留围栏源码 + <!-- ![图示 n](fig_001.png) -->
  │   │   └── 失败 → 保留原始围栏，不中断流程
  │   └── 输出新 .md（保留源码 + 注释引用）
  │
  └── Phase 3: 生成 Word（默认启用）
      调用 md_to_docx.py
      ├── 成功 → 输出 .docx
      └── 失败 → 退出码 0，stderr 打印手动命令
```

**mmdc 渲染参数**：

| 参数 | 值 | 含义 |
|------|----|------|
| `-s` | 2 | Puppeteer deviceScaleFactor，2 倍像素密度 |
| `-w` | 1400 | 渲染视口宽度（像素），复杂 flowchart 不被裁切 |
| `-H` | 1050 | 渲染视口高度（像素） |
| `-b` | white | 白色背景（适合打印和 Word 嵌入） |

---

##### `math_render.py` — LaTeX → PNG 公式渲染

```
输入：Markdown 文本
  │
  ▼ 正则匹配
  │  行内：$...$ / \(...\)
  │  块级：$$...$$ / \[...\]
  │
  ▼ 预处理
  │  \ge→\geq  \le→\leq  \land→\wedge  （mathtext 兼容映射）
  │  块级内 \newline → 压成一行
  │  \tag{1} → 式末 (1)
  │
  ▼ matplotlib mathtext（非 TeX 引擎，不依赖 LaTeX 发行版）
  │  固定字号 10.5pt
  │  渲染为 RGBA 图像
  │  保存为 PNG
  │
  ▼ 输出：替换后的 Markdown
  │  保留 $...$ 原文
  │  追加 <!-- ![公式](math_figures/...) -->
```

**关键技术选型**：使用 `matplotlib.mathtext` 而非 `pdflatex`。代价是支持的 LaTeX 命令有限（上述 `\ge→\geq` 映射就是为此），但好处是不需要在用户机器上安装完整的 LaTeX 发行版。

---

##### `iteration_dialog_log.py` — 修订记录追加器

```
输入：案件目录 + 迭代类型 + 用户说明 + 摘要 + 交付文件名
  │
  ▼ 纯 Python 标准库（无外部依赖）
  │  读取已有日志或创建新文件
  │  追加一条记录：
  │    记录时间（本地 + UTC）
  │    类型（merge/correct）
  │    用户说明摘要
  │    本轮交付文件名
  │    摘要摘录
  │
  ▼ 输出：追加后的 交底书修订对话记录.md / 综述修订记录.md
```

---

#### 5.4 工具依赖关系图

```
mermaid_render.py ──调用──→ math_render.py ──依赖──→ matplotlib
       │
       │ 调用 mmdc（Node.js 进程）
       │    └── @mermaid-js/mermaid-cli
       │          └── puppeteer → Chromium
       │
       └──调用──→ md_to_docx.py ──依赖──→ python-docx
                      │
                      └──导入──→ math_render.py（可选，自动调公式渲染）

docx_to_md.py ──依赖──→ mammoth
pptx_to_md.py ──依赖──→ python-pptx

iteration_dialog_log.py ──零外部依赖──→ 纯标准库
```

---

### 第六层：外部依赖服务

| 服务 | 用途 | 调用方式 |
|------|------|---------|
| **Google Scholar** | 学术文献检索 | 通过 Agent 内置的 `WebSearch` 工具间接调用 |
| **Semantic Scholar** | 学术文献检索（免费 API） | WebSearch 间接调用 |
| **PubMed / IEEE Xplore / ACM DL** | 专业数据库检索 | WebSearch 间接调用 |
| **arXiv** | 预印本检索 | WebSearch 间接调用 |
| **CNKI / 万方** | 中文学术文献检索 | WebSearch 间接调用 |

**与专利项目的关键区别**：文献项目**没有**自带的检索脚本，完全依赖 Agent 的 WebSearch 能力。这是因为学术文献检索主要通过公开 API 进行，Agent 的联网能力已足够。专利项目则因为国知局网站有前端 JS 风控，必须自带 Playwright 爬虫。

---

### 运行环境最低要求

| 组件 | 最低版本 | 安装方式 |
|------|---------|---------|
| Python | 3.9+ | 系统安装 |
| Node.js | ≥18 | 系统安装（仅 mermaid 图需要） |
| pip 包 | requirements.txt 中所有 | `pip install -r requirements.txt` |
| npm 包 | package.json 中 devDependencies | `cd tools && npm install` |
| Chromium | puppeteer 自动下载或手动安装 | `npx puppeteer browsers install chrome-headless-shell` |

**降级能力**：
- 不装 Node.js：mermaid 图无法渲染，但仍可生成 `.md` 文本（`mermaid_render.py` 会降级保留围栏源码）
- 不装 matplotlib：公式无法转 PNG，`md_to_docx.py` 以原文写入 Word
- 不联网：Step 4 跳过外部检索，仅基于用户材料写作

---

## 技术选型的几个关键决策

| 决策 | 选了 | 没选 | 原因 |
|------|------|------|------|
| 公式渲染 | matplotlib mathtext | pdflatex / KaTeX / MathJax | 不要求用户装 LaTeX 发行版，纯 Python 依赖 |
| Word 转换 | python-docx | pandoc / libreoffice | 纯 Python 跨平台，可精确控制字体和图片尺寸 |
| Word 读取 | mammoth | python-docx 读取 | mammoth 专门做 OOXML→Markdown 转换，比 python-docx 手动解析更稳健 |
| PPT 读取 | python-pptx | libreoffice --headless | 纯 Python，跨平台无外部进程依赖 |
| 图示渲染 | mermaid + mmdc | PlantUML / Graphviz | mermaid 代码简洁，社区活跃，渲染效果好 |
| 文献检索 | Agent WebSearch | 自带检索脚本 | 学术数据库都有公开 API，Agent 联网够用；不像专利查新需要过 WAF |
| 版本管理 | 时间戳文件名 | Git / 数据库 | 零学习成本，文件即历史 |
