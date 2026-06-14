# Lecture Pipeline - 课程讲义处理流水线

将 PPT/PDF 课程讲义自动转化为中文 PDF 文档的完整流水线工具。

## 概述

本工具封装了一套从原始课件到中文 PDF 的自动化处理流程，基于 [SoMark](https://somark.tech/) 高精度文档解析服务，支持公式、表格、图片等 21 种文档元素的精确识别与还原。

## 流水线架构

```
┌─────────────────────────────────────────────────────────────┐
│  步骤1: SoMark 文档解析                                      │
│  PPT/PDF → Markdown + images                                │
│  (支持 API / MCP / 网页端 三种接入方式)                        │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  步骤2: ZIP 解压与结构整理                                    │
│  解压 SoMark 导出包，整理目录结构                              │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  步骤3: 中文翻译                                             │
│  英文 MD → 双语中文 MD（中文(English) 格式）                  │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  步骤4: LaTeX 公式修复                                       │
│  修复 OCR 导致的公式格式问题（空格、伪影、转义等）              │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  步骤5: HTML 生成                                            │
│  MD → 自包含 HTML（base64 图片 + MathJax 公式渲染）           │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│  步骤6: PDF 生成与合并                                       │
│  HTML → PDF（Playwright 等待 MathJax 渲染）→ 合集 PDF        │
└─────────────────────────────────────────────────────────────┘
```

## 快速开始

### 环境依赖

```bash
# Python 依赖
pip install somark playwright pypdf

# Playwright 浏览器
playwright install chromium

# Node.js 依赖（可选，用于 MCP 接入）
npm install -g somark-mcp
```

### 获取 SoMark API Key

访问 [https://somark.tech/workbench/apikey](https://somark.tech/workbench/apikey) 注册并获取 API Key。SoMark 提供免费额度。

### 使用方式

#### 方式一：作为 Trae SKILL 使用

将 `.trae/skills/lecture-pipeline/` 目录放置在项目根目录的 `.trae/skills/` 下，AI 助手将在识别到相关需求时自动触发。

#### 方式二：手动执行脚本

按流水线顺序依次执行各步骤的 Python 脚本，脚本模板详见 [SKILL.md](.trae/skills/lecture-pipeline/SKILL.md)。

## 各步骤详解

### 步骤 1: SoMark 文档解析

SoMark 支持 21 种文档元素识别：标题、文字段、图片、图例、表格、表例、公式、页眉、页脚、侧边栏、脚注、目录、代码段、参考文献、二维码、印章、化学结构式等。

**三种接入方式：**

| 方式 | 适用场景 | 安装/配置 |
|------|---------|----------|
| API | 批量处理、自动化 | `pip install somark` |
| MCP | AI Agent 工作流 | `npx -y somark-mcp` |
| 网页端 | 少量文件、可视化验证 | [somark.tech](https://somark.tech/) |

**推荐解析配置：**

```python
element_formats={
    "image": "url",       # 图片以 URL 形式返回
    "formula": "latex",   # 公式以 LaTeX 格式返回
    "table": "html",      # 表格以 HTML 格式返回
}
feature_config={
    "enable_text_cross_page": True,        # 跨页文本拼接
    "enable_table_cross_page": True,       # 跨页表格拼接
    "enable_title_level_recognition": True, # 标题层级识别
    "enable_image_understanding": True,    # 图片理解
}
```

**支持的文件格式：** PDF, DOC, DOCX, PPT, PPTX, PNG, JPG, BMP, TIFF, WEBP, HEIC, HEIF, GIF

**限制：** 最大 200MB / 300 页 / QPS 1

### 步骤 2: ZIP 解压

```powershell
Get-ChildItem -Filter "*.zip" | ForEach-Object {
    Expand-Archive -Path $_.FullName -DestinationPath . -Force
}
```

### 步骤 3: 中文翻译

采用双语格式 `中文(English)`，保留公式和图片引用不变：

```markdown
# 线性代数基础(Linear Algebra Primer)
## 向量(Vector)
弥散圆(Circle of confusion)
特征值(Eigenvalue)
```

### 步骤 4: LaTeX 公式修复

修复 SoMark OCR 导致的 6 类公式问题：

| 规则 | 示例 |
|------|------|
| 下标/上标空格 | `x _ {k}` → `x_{k}` |
| 变量名空格 | `v ^ {T}` → `v^{T}` |
| $$ 块格式 | `$$` 必须独占一行 |
| OCR 伪影 | `\operatorname*{d e t}` → `\det` |
| 转义错误 | `\^{T}` → `^{T}` |
| 多余空格 | `R^{n \times  1}` → `R^{n \times 1}` |

### 步骤 5: HTML 生成

- **MathJax 3** 渲染 LaTeX 公式（CDN 加载）
- **Base64** 嵌入图片（自包含，不依赖外部文件）
- 中文排版优化（Microsoft YaHei 字体、A4 宽度）

### 步骤 6: PDF 生成与合并

- 使用 **Playwright**（非 Chrome headless 直接调用）确保 MathJax 渲染完成
- 等待 `networkidle` → 调用 `MathJax.typesetPromise()` → 等待 2 秒 → 导出 PDF
- 使用 **pypdf** 合并所有 PDF 为合集

## 项目结构

```
lecture-pipeline/
├── .trae/
│   └── skills/
│       └── lecture-pipeline/
│           └── SKILL.md          # SKILL 定义文件（含完整脚本模板）
├── README.md                     # 本文件
└── (生成的讲义目录)/
    ├── lecture_name/
    │   └── lecture_name/
    │       ├── images/           # 幻灯片截图
    │       ├── main.md           # SoMark 原始英文输出
    │       ├── 中文名.md          # 中文翻译
    │       ├── 中文名.html        # 自包含 HTML
    │       └── 中文名.pdf         # 最终 PDF
    └── 课程讲义合集.pdf           # 合并后的合集
```

## 依赖汇总

| 工具 | 安装命令 | 用途 |
|------|---------|------|
| SoMark SDK | `pip install somark` | 文档解析 |
| Playwright | `pip install playwright && playwright install chromium` | HTML 转 PDF |
| pypdf | `pip install pypdf` | PDF 合并 |
| SoMark MCP | `npx -y somark-mcp` | MCP 接入 |

## 注意事项

1. **公式渲染是核心难点**：必须使用 Playwright 等待 MathJax 渲染完成后再导出 PDF，Chrome headless 的 `--print-to-pdf` 不会等待 JavaScript 渲染
2. **图片 base64 嵌入**：HTML 中图片必须以 base64 嵌入，否则 PDF 中图片会丢失
3. **`$$` 必须独占一行**：VS Code 预览和 MathJax 都要求 `$$` 单独成行
4. **SoMark 免费额度**：访问 [https://somark.tech/workbench/purchase](https://somark.tech/workbench/purchase) 领取

## 致谢

- [SoMark](https://somark.tech/) - 高精度文档解析服务
- [MathJax](https://www.mathjax.org/) - LaTeX 公式渲染引擎
- [Playwright](https://playwright.dev/) - 浏览器自动化工具

## License

MIT
