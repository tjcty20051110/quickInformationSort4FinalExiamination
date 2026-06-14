---
name: "lecture-pipeline"
description: "Converts PPT/PDF lecture slides to Chinese PDF documents via SoMark OCR, translation, formula fix, HTML rendering, and PDF generation. Invoke when user asks to translate slides/lectures to Chinese PDF or process course materials."
---

# Lecture Pipeline: 课程讲义处理流水线

将PPT/PDF课程讲义转化为中文PDF文档的完整流水线。

## 触发条件

当用户提出以下需求时触发此SKILL：
- 将PPT/PDF讲义翻译为中文PDF
- 处理课程材料/课件
- 将幻灯片转为可阅读的中文文档
- 批量处理SoMark导出的ZIP文件

## 完整流水线

```
步骤1: SoMark文档解析 (PPT/PDF → Markdown + images)
  ↓
步骤2: ZIP解压与结构整理
  ↓
步骤3: 中文翻译 (英文MD → 双语中文MD)
  ↓
步骤4: LaTeX公式修复
  ↓
步骤5: HTML生成 (MD → 自包含HTML, base64图片 + MathJax)
  ↓
步骤6: PDF生成与合并 (HTML → PDF → 合集PDF)
```

**注意**：如果用户已有SoMark导出的ZIP文件，则跳过步骤1，从步骤2开始。

---

## 步骤1: SoMark文档解析

SoMark是一个高精度文档解析服务，能将PDF/PPT/图片转化为结构化Markdown/JSON，支持21种文档元素（标题、表格、公式、图片等）。

### 方式A: API接入（推荐用于批量处理）

**安装SDK：**
```bash
pip install somark
```

**获取API Key：** 访问 https://somark.tech/workbench/apikey

**Python调用示例：**
```python
import somark

client = somark.Client(api_key="sk-your-api-key")

result = client.extract_document(
    file_path="/path/to/lecture.pptx",
    output_formats=["markdown"],
    element_formats={
        "image": "url",       # 图片以URL形式返回
        "formula": "latex",   # 公式以LaTeX格式返回
        "table": "html",      # 表格以HTML格式返回
        "cs": "image"         # 化学结构以图片返回
    },
    feature_config={
        "enable_text_cross_page": True,       # 跨页文本拼接
        "enable_table_cross_page": True,      # 跨页表格拼接
        "enable_title_level_recognition": True, # 标题层级识别
        "enable_inline_image": True,          # 文中图还原
        "enable_table_image": True,           # 表中图还原
        "enable_image_understanding": True,   # 图片理解
        "keep_header_footer": False           # 不保留页眉页脚
    }
)

# 结果包含 markdown 内容和图片URL
markdown_content = result.markdown
```

**HTTP直接调用：**
```python
import requests

API_KEY = "sk-your-api-key"
API_URL = "https://api.somark.tech/v1/extract"

with open("lecture.pptx", "rb") as f:
    response = requests.post(
        API_URL,
        headers={"Authorization": f"Bearer {API_KEY}"},
        files={"file": f},
        data={
            "output_formats": '["markdown"]',
            "element_formats": '{"image": "url", "formula": "latex", "table": "html"}',
        }
    )

result = response.json()
```

### 方式B: MCP接入（推荐用于AI Agent工作流）

在MCP客户端配置中添加：
```json
{
    "mcpServers": {
        "somark": {
            "command": "npx",
            "args": ["-y", "somark-mcp"],
            "env": {
                "SOMARK_API_KEY": "sk-your-api-key"
            }
        }
    }
}
```

可用MCP工具：
- `check_api_key`: 检查API Key是否配置
- `set_api_key`: 运行时设置API Key
- `extract_document`: 解析文档，参数同API

### 方式C: 网页端（推荐用于少量文件）

1. 访问 https://somark.tech/
2. 上传PPT/PDF文件
3. 等待解析完成（100页约5秒）
4. 下载导出的ZIP包（包含main.md + images/目录）

### 支持的文件格式

| 类型 | 格式 |
|------|------|
| 文档 | PDF, DOC, DOCX, PPT, PPTX |
| 图片 | PNG, JPG, JPEG, BMP, TIFF, WEBP, HEIC, HEIF, GIF |

### 限制

| 约束 | 限制 |
|------|------|
| 最大文件大小 | 200 MB |
| 最大页数 | 300页 |
| 每账户QPS | 1 |

---

## 步骤2: ZIP解压与结构整理

SoMark导出的ZIP包结构为：
```
lecture_name.zip
  └── lecture_name/
      ├── images/
      │   ├── image_001.jpg
      │   ├── image_002.jpg
      │   └── ...
      └── main.md
```

**解压命令（PowerShell）：**
```powershell
# 批量解压当前目录下所有ZIP文件
Get-ChildItem -Filter "*.zip" | ForEach-Object {
    Expand-Archive -Path $_.FullName -DestinationPath . -Force
    Write-Host "已解压: $($_.Name)"
}
```

**解压后的预期目录结构：**
```
项目根目录/
  ├── lecture_1_name/
  │   └── lecture_1_name/
  │       ├── images/
  │       ├── main.md          ← SoMark原始英文输出
  │       ├── 中文名.md         ← 步骤3生成
  │       ├── 中文名.html       ← 步骤5生成
  │       └── 中文名.pdf        ← 步骤6生成
  ├── lecture_2_name/
  │   └── ...
  └── 合集.pdf                 ← 步骤6生成
```

---

## 步骤3: 中文翻译

### 翻译格式规范

**双语格式**：中文翻译后，在括号内保留英文原文。

**标题翻译：**
```markdown
# 线性代数基础(Linear Algebra Primer)
## 大纲(Outline)
## 向量(Vector)
```

**正文翻译：**
- 专有名词后附英文原文：`弥散圆(Circle of confusion)`
- 常见术语首次出现时附英文：`特征值(Eigenvalue)`
- 公式不翻译，原样保留

**列表项翻译：**
```markdown
• 向量和矩阵(Vectors and matrices)
– 基本矩阵运算(Basic Matrix Operations)
– 行列式、范数、迹(Determinants, norms, trace)
```

### 翻译规则

1. **保留所有LaTeX公式**：`$...$` 和 `$$...$$` 中的内容不做任何修改
2. **保留所有图片引用**：`![](./images/xxx.jpg)` 不做修改
3. **保留代码块**：` ```...``` ` 中的内容不做修改
4. **专有名词双语**：首次出现时附英文，如 `透视投影(Perspective Projection)`
5. **标题层级不变**：`#` `##` `###` 层级与原文一致
6. **数学符号不翻译**：如 `R^{n×1}` 保持不变

### 翻译执行方式

由AI助手直接读取每个 `main.md`，按上述规则翻译为中文md文件，保存为 `中文名.md`（与main.md同目录）。

---

## 步骤4: LaTeX公式修复

SoMark的OCR识别可能导致LaTeX公式格式问题，需要系统性修复。

### 修复规则集

**规则1: 下标/上标空格修复**
```
x _ {k}  →  x_{k}
x ^ {2}  →  x^{2}
R ^ {n}  →  R^{n}
```
正则：`_\s+\{` → `_{`，`\^\s+\{` → `^{`

**规则2: 变量名与_/^之间的空格修复**
```
v _ {1}  →  v_{1}
v ^ {T}  →  v^{T}
} _ {k}  →  }_{k}
} ^ {2}  →  }^{2}
```
正则：`([a-zA-Z\d\)\}])\s+_` → `\1_`，`([a-zA-Z\d\)\}])\s+\^` → `\1^`

**规则3: $$块格式修复**
- `$$` 必须独占一行，前后有空行
- `$$...$$` 在同一行时，拆分为多行

**规则4: OCR伪影修复**
```
\#1\#matrix A              →  A (移除伪影)
\operatorname*{d e t}      →  \det
\operatorname{d e t}       →  \det
\mathrm{m i n}             →  \min
\mathrm{m a x}             →  \max
\operatorname*{t r}        →  \operatorname{tr}
\mathsf{x}                 →  x
\mathsf{i}                 →  i
$-\det(\mathbf{A})$        →  - $\det(\mathbf{A})$ (bullet被误识别)
$-\quad$                   →  - (bullet被误识别)
```

**规则5: \^和\_转义错误修复**
```
\^{T}  →  ^{T}
\_     →  _
```
正则：`\\\^` → `^`，`\\_` → `_`（仅在公式内部）

**规则6: 多余空格修复**
```
R^{n \times  1}  →  R^{n \times 1}
```
正则：`\\times\s{2,}` → `\\times `

### 修复Python脚本模板

```python
import re
import os
import glob

def fix_formula_inner(formula):
    """修复公式内部问题"""
    # 移除 _/^ 和 { 之间的空格
    formula = re.sub(r'_\s+\{', '_{', formula)
    formula = re.sub(r'\^\s+\{', '^{', formula)
    formula = re.sub(r'_\s+([a-zA-Z\d\\])', r'_\1', formula)
    formula = re.sub(r'\^\s+([a-zA-Z\d\\])', r'^\1', formula)

    # 移除变量名与 _/^ 之间的空格
    formula = re.sub(r'([a-zA-Z\d\)])\s+_', r'\1_', formula)
    formula = re.sub(r'([a-zA-Z\d\)])\s+\^', r'\1^', formula)
    formula = re.sub(r'\}\s+_', r'}_', formula)
    formula = re.sub(r'\}\s+\^', r'}^', formula)

    # 修复OCR伪影
    formula = re.sub(r'\\operatorname\*\{d e t\}', r'\\det', formula)
    formula = re.sub(r'\\operatorname\{d e t\}', r'\\det', formula)
    formula = re.sub(r'\\mathrm\{m i n\}', r'\\min', formula)
    formula = re.sub(r'\\mathrm\{m a x\}', r'\\max', formula)
    formula = re.sub(r'\\operatorname\*\{t r\}', r'\\operatorname{tr}', formula)
    formula = re.sub(r'\\mathsf\{x\}', r'x', formula)
    formula = re.sub(r'\\mathsf\{i\}', r'i', formula)
    formula = re.sub(r'\#1\#matrix\s*', '', formula)

    # 修复 \^ 和 \_ bug
    formula = re.sub(r'\\(\^)', r'\1', formula)
    formula = re.sub(r'\\(_)', r'\1', formula)

    return formula

def fix_content(content):
    """全面修复内容"""
    # 修复 $$ 块格式
    def fix_display_math(match):
        formula = match.group(1).strip()
        formula = fix_formula_inner(formula)
        return f'\n\n$$\n{formula}\n$$\n\n'

    content = re.sub(r'\$\$\s*(.+?)\s*\$\$', fix_display_math, content, flags=re.DOTALL)

    # 修复行内公式
    def fix_inline_math(match):
        formula = match.group(1)
        if '$$' in match.group(0):
            return match.group(0)
        formula = fix_formula_inner(formula)
        return f'${formula}$'

    content = re.sub(r'(?<!\$)\$(?!\$)([^\$\n]+?)\$(?!\$)', fix_inline_math, content)

    # 清理多余空行
    content = re.sub(r'\n{4,}', '\n\n\n', content)

    return content

# 批量处理
all_md = glob.glob(r'**/*.md', recursive=True)
chinese_files = [f for f in all_md if os.path.basename(f) != 'main.md']

for f in sorted(chinese_files):
    with open(f, 'r', encoding='utf-8') as fh:
        content = fh.read()
    new_content = fix_content(content)
    with open(f, 'w', encoding='utf-8') as fh:
        fh.write(new_content)
    print(f"已修复: {os.path.basename(f)}")
```

---

## 步骤5: HTML生成

将中文Markdown转为自包含HTML文件，使用MathJax渲染公式，图片以base64嵌入。

### HTML模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>{标题}</title>
<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']],
    processEscapes: true
  },
  options: {
    skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']
  }
};
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Microsoft YaHei", "PingFang SC", "Segoe UI", sans-serif;
    max-width: 1100px;
    margin: 40px auto;
    padding: 20px 40px;
    line-height: 1.6;
    color: #333;
    background: #fff;
  }
  h1, h2, h3, h4, h5, h6 {
    color: #2c3e50;
    border-bottom: 1px solid #eaecef;
    padding-bottom: 0.3em;
    margin-top: 24px;
    margin-bottom: 16px;
  }
  h1 { font-size: 2em; }
  h2 { font-size: 1.5em; }
  h3 { font-size: 1.25em; }
  p { margin: 12px 0; }
  img {
    max-width: 100%;
    display: block;
    margin: 16px auto;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }
  pre {
    background: #f6f8fa;
    border-radius: 6px;
    padding: 16px;
    overflow: auto;
    line-height: 1.4;
  }
  code {
    font-family: "Cascadia Code", "Fira Code", Consolas, "Courier New", monospace;
    background: #f6f8fa;
    padding: 2px 6px;
    border-radius: 3px;
    font-size: 0.9em;
  }
  pre code { background: none; padding: 0; }
  table { border-collapse: collapse; margin: 16px 0; }
  table td, table th { border: 1px solid #ddd; padding: 8px 12px; }
  mjx-container { overflow-x: auto; overflow-y: hidden; }
  .mjx-chtml { font-size: 110% !important; }
</style>
</head>
<body>
{body内容}
</body>
</html>
```

### md_to_html Python脚本模板

```python
import re
import os
import glob
import base64
import html
import sys

sys.stdout = open(sys.stdout.fileno(), mode='w', encoding='utf-8', buffering=1)

def get_image_base64(image_path):
    """读取图片并转换为base64"""
    if not os.path.exists(image_path):
        return None
    with open(image_path, 'rb') as f:
        data = f.read()
    ext = os.path.splitext(image_path)[1].lower()
    mime = 'image/jpeg' if ext in ['.jpg', '.jpeg'] else 'image/png' if ext == '.png' else 'image/gif'
    return f"data:{mime};base64,{base64.b64encode(data).decode('ascii')}"

def fix_formula(formula):
    """修复LaTeX公式的常见问题"""
    formula = re.sub(r'_\s+\{', '_{', formula)
    formula = re.sub(r'\^\s+\{', '^{', formula)
    formula = re.sub(r'_\s+([a-zA-Z\d\\])', r'_\1', formula)
    formula = re.sub(r'\^\s+([a-zA-Z\d\\])', r'^\1', formula)
    formula = re.sub(r'([a-zA-Z\d\)\}])\s+_', r'\1_', formula)
    formula = re.sub(r'([a-zA-Z\d\)\}])\s+\^', r'\1^', formula)
    formula = re.sub(r'\\\^', '^', formula)
    formula = re.sub(r'\\_', '_', formula)
    return formula

def process_inline(text, image_dir):
    """处理行内markdown"""
    placeholders = []
    def save_math(m):
        idx = len(placeholders)
        fixed = fix_formula(m.group(1))
        placeholders.append(f'${fixed}$')
        return f'\x00MATH{idx}\x00'

    text = re.sub(r'(?<!\$)\$(?!\$)([^\$\n]+?)\$(?!\$)', save_math, text)

    def replace_img(m):
        img_rel = m.group(1)
        clean = img_rel.lstrip('./')
        full = os.path.join(image_dir, clean)
        b64 = get_image_base64(full)
        if b64:
            return f'<img src="{b64}" alt="" />'
        return f'<img src="{img_rel}" alt="" />'
    text = re.sub(r'!\[\]\(\./([^)]+)\)', replace_img, text)

    for i, p in enumerate(placeholders):
        text = text.replace(f'\x00MATH{i}\x00', p)
    return text

def md_to_html(md_content, image_dir, title):
    """将markdown内容转换为HTML"""
    lines = md_content.split('\n')
    out = []
    i = 0
    n = len(lines)
    in_code = False

    while i < n:
        line = lines[i]
        stripped = line.strip()

        if stripped.startswith('```'):
            if not in_code:
                lang = stripped[3:].strip()
                out.append(f'<pre><code class="language-{html.escape(lang)}">' if lang else '<pre><code>')
                in_code = True
            else:
                out.append('</code></pre>')
                in_code = False
            i += 1
            continue
        if in_code:
            out.append(html.escape(line))
            i += 1
            continue

        if stripped == '$$':
            j = i + 1
            formula_lines = []
            while j < n:
                if lines[j].strip() == '$$':
                    break
                formula_lines.append(lines[j])
                j += 1
            formula = '\n'.join(formula_lines).strip()
            formula = fix_formula(formula)
            out.append(f'$$\n{formula}\n$$')
            i = j + 1
            continue

        if not stripped:
            out.append('')
            i += 1
            continue

        m = re.match(r'^(#{1,6})\s+(.+)$', stripped)
        if m:
            level = len(m.group(1))
            content = process_inline(m.group(2), image_dir)
            out.append(f'<h{level}>{content}</h{level}>')
            i += 1
            continue

        out.append(f'<p>{process_inline(line, image_dir)}</p>')
        i += 1

    body = '\n'.join(out)

    full_html = f'''<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>{html.escape(title)}</title>
<script>
window.MathJax = {{
  tex: {{
    inlineMath: [['$', '$'], ['\\\\(', '\\\\)']],
    displayMath: [['$$', '$$'], ['\\\\[', '\\\\]']],
    processEscapes: true
  }},
  options: {{
    skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code']
  }}
}};
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
  body {{
    font-family: -apple-system, BlinkMacSystemFont, "Microsoft YaHei", "PingFang SC", "Segoe UI", sans-serif;
    max-width: 1100px;
    margin: 40px auto;
    padding: 20px 40px;
    line-height: 1.6;
    color: #333;
    background: #fff;
  }}
  h1, h2, h3, h4, h5, h6 {{
    color: #2c3e50;
    border-bottom: 1px solid #eaecef;
    padding-bottom: 0.3em;
    margin-top: 24px;
    margin-bottom: 16px;
  }}
  h1 {{ font-size: 2em; }}
  h2 {{ font-size: 1.5em; }}
  h3 {{ font-size: 1.25em; }}
  p {{ margin: 12px 0; }}
  img {{
    max-width: 100%;
    display: block;
    margin: 16px auto;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }}
  pre {{
    background: #f6f8fa;
    border-radius: 6px;
    padding: 16px;
    overflow: auto;
    line-height: 1.4;
  }}
  code {{
    font-family: "Cascadia Code", "Fira Code", Consolas, "Courier New", monospace;
    background: #f6f8fa;
    padding: 2px 6px;
    border-radius: 3px;
    font-size: 0.9em;
  }}
  pre code {{ background: none; padding: 0; }}
  table {{ border-collapse: collapse; margin: 16px 0; }}
  table td, table th {{ border: 1px solid #ddd; padding: 8px 12px; }}
  mjx-container {{ overflow-x: auto; overflow-y: hidden; }}
  .mjx-chtml {{ font-size: 110% !important; }}
</style>
</head>
<body>
{body}
</body>
</html>'''
    return full_html

# 批量处理
all_md = glob.glob(r'**/*.md', recursive=True)
chinese_files = [f for f in all_md if os.path.basename(f) != 'main.md']

for f in sorted(chinese_files):
    with open(f, 'r', encoding='utf-8') as fh:
        content = fh.read()
    image_dir = os.path.dirname(f)
    title = os.path.splitext(os.path.basename(f))[0]
    html_content = md_to_html(content, image_dir, title)
    html_path = os.path.splitext(f)[0] + '.html'
    with open(html_path, 'w', encoding='utf-8') as fh:
        fh.write(html_content)
    print(f"已生成: {os.path.basename(html_path)}")
```

---

## 步骤6: PDF生成与合并

### 6.1 HTML转PDF（使用Playwright）

**重要**：必须使用Playwright而非Chrome headless直接调用，因为需要等待MathJax渲染完成。

**安装依赖：**
```bash
pip install playwright
playwright install chromium
```

**Playwright PDF生成脚本模板：**
```python
import os
import glob
from playwright.sync_api import sync_playwright

def wait_for_mathjax(page, timeout=30000):
    """等待MathJax完成渲染"""
    try:
        page.wait_for_function(
            "() => window.MathJax && window.MathJax.typesetPromise",
            timeout=timeout
        )
        page.evaluate("""
            async () => {
                if (window.MathJax && window.MathJax.typesetPromise) {
                    await window.MathJax.typesetPromise();
                }
            }
        """)
        page.wait_for_timeout(2000)
        return True
    except Exception as e:
        print(f"    MathJax等待超时或出错: {e}")
        return False

def html_to_pdf(browser, html_path, pdf_path):
    """将单个HTML文件转换为PDF"""
    file_url = "file:///" + html_path.replace("\\", "/")
    page = browser.new_page()
    try:
        page.goto(file_url, wait_until="networkidle", timeout=60000)
        wait_for_mathjax(page, timeout=30000)
        page.pdf(
            path=pdf_path,
            format="A4",
            print_background=True,
            margin={"top": "20mm", "bottom": "20mm", "left": "15mm", "right": "15mm"}
        )
        return os.path.exists(pdf_path)
    except Exception as e:
        print(f"    错误: {e}")
        return False
    finally:
        page.close()

def main():
    all_html = glob.glob(r'**/*.html', recursive=True)
    print(f"找到 {len(all_html)} 个HTML文件")

    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        success = 0
        failed = []

        for i, html_path in enumerate(sorted(all_html), 1):
            pdf_path = os.path.splitext(html_path)[0] + '.pdf'
            name = os.path.basename(html_path)
            print(f"[{i}/{len(all_html)}] {name}")

            if html_to_pdf(browser, html_path, pdf_path):
                size = os.path.getsize(pdf_path) / 1024
                print(f"    OK ({size:.1f} KB)")
                success += 1
            else:
                print(f"    FAIL")
                failed.append(html_path)

        browser.close()

    print(f"成功: {success}/{len(all_html)}")
    if failed:
        print(f"失败: {len(failed)}")
        for f in failed:
            print(f"  - {f}")

if __name__ == "__main__":
    main()
```

**关键点：**
- `wait_until="networkidle"` 确保MathJax CDN脚本加载完成
- 主动调用 `MathJax.typesetPromise()` 触发公式渲染
- 额外等待2秒确保CHTML绘制完成
- A4格式，20mm上下边距，15mm左右边距

### 6.2 PDF合并

**安装依赖：**
```bash
pip install pypdf
```

**合并脚本模板：**
```python
import glob
import os
from pypdf import PdfWriter, PdfReader

pdfs = sorted(glob.glob(r'**/*.pdf', recursive=True))
# 排除合集文件本身
pdfs = [p for p in pdfs if '合集' not in os.path.basename(p)]
print(f"找到 {len(pdfs)} 个PDF文件")

writer = PdfWriter()
for i, pdf in enumerate(pdfs, 1):
    name = os.path.basename(pdf)
    print(f"[{i}/{len(pdfs)}] 添加: {name}")
    reader = PdfReader(pdf)
    for page in reader.pages:
        writer.add_page(page)

output = '课程讲义合集.pdf'
with open(output, 'wb') as f:
    writer.write(f)

size = os.path.getsize(output) / (1024 * 1024)
print(f"\n合并完成: {output} ({size:.1f} MB)")
```

---

## 依赖汇总

| 工具 | 安装命令 | 用途 |
|------|---------|------|
| SoMark SDK | `pip install somark` | 文档解析 |
| Playwright | `pip install playwright && playwright install chromium` | HTML转PDF |
| pypdf | `pip install pypdf` | PDF合并 |
| SoMark MCP | `npx -y somark-mcp` | MCP接入 |

## 注意事项

1. **公式渲染是核心难点**：必须使用Playwright等待MathJax渲染完成后再导出PDF，Chrome headless的`--print-to-pdf`不会等待JavaScript渲染
2. **图片base64嵌入**：HTML中图片必须以base64嵌入，否则PDF中图片会丢失
3. **$$必须独占一行**：VS Code预览和MathJax都要求`$$`单独成行
4. **SoMark免费额度**：SoMark提供免费额度，访问 https://somark.tech/workbench/purchase 领取
