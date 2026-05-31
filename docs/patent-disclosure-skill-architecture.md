# patent-disclosure-skill 架构拆解报告

> 从项目文档到可交付的中国专利技术交底书 —— 全流程自动化技能包的原理分析。

---

## 一、项目概况

| 维度 | 说明 |
|------|------|
| 项目名称 | patent-disclosure-skill |
| 版本 | v1.8.9 |
| 作者 | [handsomestWei](https://github.com/handsomestWei/) |
| 定位 | Agent Skills 标准化技能包 |
| 适用宿主 | Claude Code / Cursor / OpenClaw 等支持 AgentSkills 协议的平台 |
| 核心产出 | 中国专利技术交底书（.md + .docx） |
| 许可证 | MIT |

---

## 二、架构总览：三层分离

项目遵循 [AgentSkills.io](https://agentskills.io) 规范，采用 **指令与执行分离** 的架构：

```
patent-disclosure-skill/
├── SKILL.md               ← 编排层：触发条件、工具映射、主流程、检查清单
├── prompts/               ← 指令层：11 个分步 Prompt 模板（Agent 按需 Read）
│   ├── intake.md                    Step 1  边界收敛
│   ├── project_scan.md              Step 2  项目扫描
│   ├── patent_points_analyzer.md    Step 3-4 专利点挖掘与融合
│   ├── prior_art_search.md          Step 5  联网查新
│   ├── disclosure_preview.md        Step 6  摘要预览
│   ├── disclosure_builder.md        Step 7  交底书成稿
│   ├── template_reference.md        Step 7  章节模版与图示规范
│   ├── disclosure_self_check.md     Step 8  内部自检
│   ├── iteration_context.md         迭代入口
│   ├── merger.md                    增量合并
│   └── correction_handler.md        对话纠正
├── tools/                 ← 执行层：7+ 个可独立复用的 Python/Node 脚本
│   ├── cnipa_epub_search.py         国知局查新（一步检索+解析）
│   ├── cnipa_epub_crawler.py        Playwright 爬虫（原始拉取）
│   ├── cnipa_epub_parse.py          HTML 解析器（三层兜底）
│   ├── mermaid_render.py            图示渲染 + 定稿流水线
│   ├── md_to_docx.py                Markdown → Word 转换
│   ├── docx_to_md.py                Word → Markdown（逆向）
│   ├── pptx_to_md.py                PowerPoint → Markdown（逆向）
│   ├── math_render.py               LaTeX → PNG 公式渲染
│   └── iteration_dialog_log.py      迭代对话记录留档
├── docs/                  ← 文档层
├── examples/              ← 示例原材料
└── outputs/               ← 用户产出目录（.gitignore 忽略）
```

**设计原则**：
- **指令与执行解耦**：`prompts/` 定义「做什么」，`tools/` 实现「怎么做」，Agent 每次只需 `Read` 当前步骤对应的 prompt，避免单文件过长耗尽上下文
- **工具可独立运行**：每个 `.py` 脚本不依赖 Agent，可手动在命令行使用
- **环境变量驱动**：通过 `CLAUDE_SKILL_DIR` 让技能在不同宿主间无缝迁移

---

## 三、核心流程：8 步流水线

```
用户触发
    ↓
Step 1  边界收敛 (intake.md)           ← 3 个最小问题锁定案件边界
    ↓
Step 2  项目扫描 (project_scan.md)     ← 四档优先级扫描 + Office→MD 预转换
    ↓
Step 3-4 专利点挖掘 (analyzer.md)      ← 3~5 候选点 → 融合为 1 篇最优方案
    ↓
Step 5  联网查新 (prior_art_search.md) ← 国知局优先，WebSearch 降级
    ↓
Step 6  摘要预览 (preview.md)          ← 用户可跳过
    ↓
Step 7  交底书成稿 (builder.md)        ← mermaid 框图 + LaTeX + 脱敏 + MD+Word 双出
    ↓
Step 8  内部自检 (self_check.md)       ← 逻辑闭环 + 公式一致性 + 格式引用
    ↓
交付：{案件名}_{YYYYMMDDHHmmss}.md + .docx
    ↓
迭代：merger.md / correction_handler.md（自动意图识别）
```

---

### Step 1: 边界收敛

3 个问题，信息不全可跳过，Agent 后续推断并注明假设：

- Q1: 技术主题或产品模块（一句话）
- Q2: 专利类型倾向（方法 / 系统 / 装置 / 暂不确定）
- Q3: 文头联系人（填写或「待填写」）

**设计意图**：避免开局问一堆问题把用户吓跑，先跑起来再说。

---

### Step 2: 项目扫描

按四档优先级分层读取项目文件：

| 优先级 | 文档类型 | 关注内容 |
|--------|----------|----------|
| 1 | 已有专利文档 | 专利点分析、交底书、申报建议 |
| 2 | 详细设计/方案文档 | 算法流程、方案对比、技术决策 |
| 3 | 核心实现代码 | 算法、规则引擎、状态机、调度机制 |
| 4 | 系统设计文档 | 架构、模块划分、数据流 |

**关键机制 —— Office 文档强制预转换**：
Agent 无法解析二进制 Office 格式，所以扫描中遇到 `.docx`/`.pptx` **必须先转 Markdown 再读**：

```bash
python3 tools/docx_to_md.py -i design.docx -o design.md  # mammoth → MD + 图片抽取
python3 tools/pptx_to_md.py -i deck.pptx -o deck.md      # python-pptx → 按页导出
```

独立图片目录则跳过——通常与 Office 内嵌图重复，且 AI 识图边际收益低。

---

### Step 3-4: 专利点挖掘与融合

- **Step 3**：列出 3-5 个候选专利点（背景、创新点、区别、可实施性）
- **Step 4**：检查是否可合并为「方法+系统」类专利，突出**组合创新**

**输出策略**：默认产出最有价值的一篇，不贪多。选定依据：创新性 > 可授权性 > 方案完整性。

---

### Step 5: 查新 —— 技术上最复杂的一步

分层降级策略：

```
优先级 A：国知局公布公告站 (epub.cnipa.gov.cn)
  ├── cnipa_epub_search.py   ← 首选：一步检索+解析，HTML 仅内存处理不落盘
  ├── cnipa_epub_crawler.py  ← 需整句 AND 或保存结果页 HTML 时使用
  └── cnipa_epub_parse.py    ← 仅解析已保存的 HTML 文件

优先级 B：Google Patents / Google Scholar（A 失败后降级）
  └── 通过 WebSearch 检索，补充公开源 URL
```

#### 为什么必须用 Playwright 而不是 requests？

国知局公布站有前端 JS 风控层。访客首次到达时页面上**不存在**检索输入框 `#searchStr`——必须等浏览器执行完 JS、通过验证后，DOM 中才会动态出现检索框。纯 HTTP 抓取永远拿不到可用首页。

```
时间线：
  0s    page.goto(首页) → 服务器返回基础 HTML（无 #searchStr）
  0-180s 每 3 秒轮询 page.query_selector("#searchStr")  ← 等待 WAF 放行
  出现后  page.fill("#searchStr", keyword) → form.submit() → 等待结果页 load
```

#### 反反爬策略

```python
# 1. 伪装浏览器指纹
user_agent = "Mozilla/5.0 ... Chrome/120.0.0.0"
locale = "zh-CN"
viewport = {"width": 1280, "height": 900}

# 2. 关闭 webdriver 自动化标记
chromium.launch(args=["--disable-blink-features=AutomationControlled"])

# 3. 结果页安定等待：load → networkidle → sleep 800ms（防半截 DOM）
# 4. 安全取内容：若页面导航中，退避重试最多 10 次
```

不覆盖的场景：图形/滑块验证码、强制登录。一旦站点升级启用这些，Agent 自动降级到 WebSearch。

#### Agent 侧关键设计 —— 分多次调用

国知局检索框对多词按 AND 理解，专业词叠加极易 0 条。因此要求 Agent：

1. 归纳 2-8 个语义块（如「批任务调度」「异构集群」「任务队列重排」）
2. **每次 Bash 只传一个词**，分多次独立调用
3. Agent 自行按 `pub_number` 去重合并多次 `EPUB_HITS_JSON`

```bash
# 错误：整句 AND，大概率 0 条
python3 cnipa_epub_search.py "知识库检索增强大语言模型"

# 正确：分三次，每次一词
python3 cnipa_epub_search.py "知识库"
python3 cnipa_epub_search.py "检索增强"
python3 cnipa_epub_search.py "大语言模型"
# Agent 在推理中合并三次结果，按 pub_number 去重
```

#### stdout/stderr 分离

```python
# stdout：仅一行 JSON，供 Agent 稳定解析
print("EPUB_HITS_JSON:", json.dumps(hits, ensure_ascii=False))

# stderr：全 ASCII，避免 Windows PowerShell 中文乱码被误判为错误
print("EPUB_NOTE: html_bytes=%d disk=0" % len(last_html), file=sys.stderr)
```

Agent 只看 stdout 上的 `EPUB_HITS_JSON` 行。避免因终端编码问题误判「未命中」而错误降级。

#### abstract 字段强制使用

若命中条目含 `abstract`（从国知局结果页 dd/dt 块解析的摘要），Agent 必须：
1. 先充分理解摘要的技术领域、问题、手段、效果
2. 消化后用自己话概括为「方案概括 + 应用 + 局限」
3. 禁止仅凭标题臆造、大段粘贴官方摘要、或与摘要矛盾的表述

---

### Step 6: 摘要预览

输出结构化摘要（专利点名称、技术问题、3-6 条核心创新、与最相近现有技术的区别），给用户确认方向。用户可跳过。

---

### Step 7: 交底书成稿 —— 最复杂的步骤

#### 章节结构

```
一、相关技术背景与现有技术
  1.1 现有技术（按方向分类，含 URL，abstract 消化后概括）
  1.2 现有技术缺点
二、本发明所要解决的技术问题
三、技术方案详细阐述
  3.1 背景
  3.2 系统框图（mermaid → PNG）
  3.3 模块功能说明（作用与关联，非输入输出）
  3.4 系统流程说明（mermaid → PNG）
  3.4.1 符号与公式（先定义再写式，跨节同形）
  3.5 关键技术参数
四、与现有技术相比的优点
五、技术关键点和欲保护点
六、其它（实施例、技术效果）
```

#### 脱敏机制

| 类型 | 方式 | 理由 |
|------|------|------|
| 业务/行业 | 通用描述 | 保护商业秘密 |
| 分类标签 | A/B/C 替代 | 去产品化 |
| 数值 | 范围或「一定规模」 | 扩大保护，避免自限 |
| 公司/产品名 | 删除或「某系统」 | 去品牌化 |

#### 交付流水线：Markdown + Word 双出

```
草稿 .md (含 mermaid 围栏 + LaTeX)
  ↓
mermaid_render.py  ← 核心管线脚本
  ├── math_render.py (matplotlib) → LaTeX → PNG  (math_figures/)
  ├── mmdc (mermaid-cli)         → mermaid → PNG (mermaid_figures/)
  │     参数: -s 2 -w 1400 -H 1050 (2x 像素密度，Word 中锐利)
  │     成功: 保留围栏源码 + <!-- ![图示 n](xxx.png) --> 注释
  │     失败: 保留原始围栏，不中断流程（该块以代码块进 Word）
  ├── 写出定稿 .md
  └── 调用 md_to_docx.py → 同名 .docx
        ├── 公式图统一 0.17" 高度嵌入（行内/块级视觉一致）
        ├── 框图/流程图 5.5"×8.2" 等比缩放
        └── 标题映射 Word Heading 1-9 + 宋体/黑体/Consolas
```

**为什么用 HTML 注释？** `<!-- ![图示](path.png) -->` 在 Markdown 预览中不显示（避免围栏+图片双重渲染），但 `md_to_docx.py` 能解析注释并嵌入 PNG 到 Word。

**降级设计**：单块 mermaid 失败不中断 → Word 生成失败也不中断（退出码 0，stderr 打印手动命令）。

#### 公式体例规范

| 规则 | ✅ | ❌ |
|------|----|----|
| 维度用下标 | `b_{i,\mathrm{cpu}}` | `b_i^{cpu}`（上标→幂次混淆） |
| 字母不二义 | 任务用 b，节点用 g | 任务和节点共用 b |
| 分隔符统一 | `\(...\)` / `\[...\]` 或 `$...$` / `$$...$$` 全文二选一 | 混用 |
| 符号表先行 | 3.4.1 先定义所有符号再写公式 | 先写公式后定义 |
| 跨节同形 | 3.4.1 = 3.5 = 第六章 = 正文公式 | 四处符号名不一致 |

---

### Step 8: 内部自检

分三大维度，**内部执行，不写入正文**：

| 维度 | 核心检查项 |
|------|-----------|
| 8.1 逻辑与闭环 | 方案是否完整闭环？模块关联是否清晰？第五章与第三章是否呼应？ |
| 8.2 公式与参数一致 | 公式是否有笔误？不等式方向与文字是否一致？与流程是否可互推？边界情形是否矛盾？ |
| 8.3 格式与引用 | 文件名是否含时间戳？URL 是否可访问？文末是否干净？1.1 是否暴露内部流程用语？ |

**关键约束**：发现问题直接改稿，不向用户单独输出自检报告。公式有误修公式并联动改 3.4/3.5/第六章，而非仅提示用户。

---

## 四、迭代模式：自动意图识别

迭代模式的核心设计是**不要求用户说固定关键词**，而是根据自然语言意图自动路由：

```
用户输入
  ├── 补充材料、扩展章节 → merger.md
  │     └── 非破坏性合并：追加/局部重写，不推翻无关章节
  ├── 指出错误、参数不符 → correction_handler.md
  │     └── 分类处理：技术事实 / 符号公式 / 查新区别 / 保护点表述
  └── 重新挖掘 → 回到 Step 3（仅用户明确要求时）
```

**每次迭代的强制产出**：
1. 新时间戳文件 `{案件名}_{YYYYMMDDHHmmss}.md/.docx`（永不覆盖旧稿）
2. 案件目录追加 `交底书修订对话记录.md`
3. 对话中输出「合并摘要（留档）」或「纠正摘要（留档）」

**执行门禁**：merger 和 correction_handler 开头有不可跳过的门禁指令，强制要求先读 `iteration_context.md` → 读基准稿 → 落盘新文件，禁止在迭代意图成立时跑回全文专利点分析。

---

## 五、查新解析器：三层兜底策略

`cnipa_epub_parse.py` 解析国知局结果页 HTML 时，按以下优先级匹配：

```
策略 1: 表格行正则
  └── <tr> 中提取 title 属性 / <a href> / CN...公开号

策略 2: 卡片布局（新版公布模式）
  └── div.item → h1.title + qrcode title + dt/dd 摘要块（含折叠 span.alltxt）

策略 3: 链接回退
  └── 所有 <a href> 指向 /patent/ /dxb/ /sw/ detail show 的链接
```

输出标准化的 `EpubSearchHit` 数据结构：

| 字段 | 说明 |
|------|------|
| `title` | 专利标题（从 h1.title 或 title 属性提取） |
| `pub_number` | 公开号（CN...A/B 或 ZL...） |
| `link` | 详情页完整 URL（相对路径自动拼接为绝对） |
| `abstract` | 摘要（仅卡片布局下从 dt/dd 提取，含折叠 span） |

---

## 六、md_to_docx 转换器：Markdown → Word 映射

| Markdown 元素 | Word 输出 |
|---------------|-----------|
| `#`–`######` | Word 内置标题 1–9（导航窗格可用） |
| 段落 | 宋体 10.5pt，`**粗体**`、`` `代码` `` 混排 |
| `- / *` 列表 | 项目符号列表 |
| `1.` 列表 | 编号列表 |
| `` ``` `` 围栏 | Consolas 等宽代码块 |
| `\|...\|` 表格 | Table Grid 样式（支持 `\( \)` / `$ $` / `<!-- -->` 中竖线不拆分） |
| `![](...)` 图片 | 读像素尺寸，在 5.5"×8.2" 上限内等比缩放嵌入 |
| `<!-- ![图示](...) -->` | 解析注释引用嵌入 PNG（mermaid 定稿标记） |
| `$...$` / `$$...$$` / `\(...\)` / `\[...\]` | 自动调 math_render 转 PNG，失败则原文写入 |

**图片等比缩放算法**：先按宽优先计算高度，若超出上限则改为按高优先计算宽度，确保竖长图不会超出页边界。

---

## 七、关键设计决策总结

| 决策 | 理由 |
|------|------|
| prompts 分文件 | 避免单文件过大耗尽上下文；Agent 每次只 Read 当前步骤 |
| 工具脚本与流程解耦 | 脚本可独立测试；Agent 可按需选用（如无 Playwright 则降级 WebSearch） |
| 查新优先国知局 | 中国专利审查主要参考国知局数据，最权威及时 |
| 分多次调用国知局 | 单次多词 AND 极易 0 条；单词广召回 + Agent 合并去重覆盖面更大 |
| HTML 注释隐藏图片引用 | Markdown 预览不显示重复图，Word 仍嵌入 PNG |
| 强制时间戳命名 | 同目录多文件即版本历史；无需额外版本管理 |
| 公式图统一 0.17" 高度 | 避免块级式过大、行内式过小，全文公式视觉一致 |
| 单块 mermaid 失败不中断 | 一个图失败不应阻塞整个交付流程 |
| 自检不写入正文 | 内部质量保证，代理人不需要看到 |
| 自动意图路由 | 用户说「这里参数不对」时自动走 correction，无需学固定命令 |

---

## 八、目录约定

| 路径 | 说明 |
|------|------|
| `SKILL.md` | 入口：触发条件、工具映射、步骤流程、自检清单 |
| `prompts/` | 11 个分步指令模板，Agent 按需 Read |
| `tools/` | 可独立执行的可选脚本 |
| `docs/` | PRD、结构说明、效果截图 |
| `examples/` | 虚构示例原材料（可随仓库提交） |
| `outputs/` | 用户产出目录（被 .gitignore 忽略） |
| `outputs/{案件标识}/` | 单案产出：时间戳 .md/.docx + 修订对话记录 |
