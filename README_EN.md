# Lecture Pipeline: From PPT/PDF to Beautiful Chinese PDF

**Transform unreadable English PPT slides into well-formatted, Chinese PDF documents with properly rendered math formulas.**

By tjcty20051110 in AI Tools > Document Processing

Published on June 14th, 2026 (cc) BY-NC-SA

---

## The Problem: Raw PPTs Are Unusable for LLMs

![](./img/former_picture.png)

English PPT slides are notoriously difficult to work with:

- **Unstructured text**: Bullet points scattered across slides with no clear hierarchy
- **Math formulas as images**: Equations like $R^{n \times 1}$ are rendered as bitmaps, making them impossible to extract or edit
- **Mixed layouts**: Text, images, tables, and formulas all crammed together
- **No semantic structure**: LLMs can't understand slide boundaries or topic transitions

When you try to feed raw PPT content to an LLM, you get garbled text, broken formulas, and lost context. The result is unusable for learning, reference, or further processing.

---

## The Solution: A 6-Step Pipeline

I built a complete pipeline that turns any PPT/PDF lecture into a beautifully formatted Chinese PDF with all formulas perfectly rendered. Here's how it works:

---

## Step 1: Parse with SoMark (OCR + Structure Extraction)

![](./img/somark_demo.png)

The first step is **SoMark**, a high-precision document parsing service that converts PDFs and images into structured Markdown/JSON. Unlike traditional OCR, SoMark preserves:

- **Heading hierarchy** — so LLMs understand document sections
- **Tables** — fully reconstructed instead of flattened text
- **Formulas** — converted to LaTeX (e.g., `$\mathbf{v} = \begin{bmatrix}v_1 \\ v_2 \\ \vdots \\ v_n\end{bmatrix}$`)
- **Multi-column layouts** — reading order preserved
- **Cross-page elements** — tables and text spanning multiple pages are merged

### How to Use SoMark

**Option A: Web Interface (for small batches)**

1. Go to [https://somark.tech/](https://somark.tech/)
2. Upload your PPT/PDF file
3. Wait for parsing (100 pages ≈ 5 seconds)
4. Download the exported ZIP package containing `main.md` + `images/`

**Option B: API (for automation)**

```python
import somark

client = somark.Client(api_key="sk-your-api-key")

result = client.extract_document(
    file_path="lecture.pptx",
    output_formats=["markdown"],
    element_formats={
        "image": "url",
        "formula": "latex",   # Key: formulas as LaTeX!
        "table": "html",
    },
    feature_config={
        "enable_text_cross_page": True,
        "enable_table_cross_page": True,
        "enable_title_level_recognition": True,
    }
)
```

**Option C: MCP Server (for AI Agent workflows)**

Add to your MCP client config:

```json
{
    "mcpServers": {
        "somark": {
            "command": "npx",
            "args": ["-y", "somark-mcp"],
            "env": { "SOMARK_API_KEY": "sk-your-api-key" }
        }
    }
}
```

---

## Step 2: Extract and Organize

Unzip the SoMark export. The structure looks like this:

```
lecture_name.zip
  └── lecture_name/
      ├── images/
      │   ├── image_001.jpg
      │   ├── image_002.jpg
      │   └── ...
      └── main.md          ← Raw English Markdown
```

**PowerShell one-liner to batch-unzip:**

```powershell
Get-ChildItem -Filter "*.zip" | ForEach-Object {
    Expand-Archive -Path $_.FullName -DestinationPath . -Force
}
```

---

## Step 3: Translate to Chinese (Bilingual Format)

Translate the English `main.md` into Chinese while preserving all formulas and image references. Use a **bilingual format** where the Chinese translation is followed by the original English in parentheses:

```markdown
# 线性代数基础(Linear Algebra Primer)
## 向量(Vector)

• 列向量 $v \in \mathbb{R}^{n \times 1}$，其中

$$\mathbf{v} = \begin{bmatrix}v_1 \\ v_2 \\ \vdots \\ v_n\end{bmatrix}$$

• 行向量 $v^T \in \mathbb{R}^{1 \times n}$，其中

$$\mathbf{v}^T = \begin{bmatrix}v_1 & v_2 & \ldots & v_n\end{bmatrix}$$

T 表示转置运算(T denotes the transpose operation)
```

**Translation rules:**

1. **Keep all LaTeX formulas untouched** — `$...$` and `$$...$$` are sacred
2. **Keep all image references** — `![](./images/xxx.jpg)` stays as-is
3. **Keep code blocks unchanged**
4. **First occurrence of technical terms**: bilingual, e.g., `Eigenvalue (特征值)`
5. **Preserve heading levels** — `#` `##` `###` stay the same

---

## Step 4: Fix LaTeX Formula Glitches

SoMark's OCR is excellent, but math formulas often need cleanup. Here are the 6 most common issues and fixes:

### Issue 1: Spaces around subscripts/superscripts

```
Before: x _ {k}      After: x_{k}
Before: x ^ {2}      After: x^{2}
Before: v ^ {T}      After: v^{T}
```

**Regex fix:** `_(\s+\{` → `_{`, `\^(\s+\{` → `^{`

### Issue 2: Spaces between variable and _/^

```
Before: v _1         After: v_1
Before: R ^{n}       After: R^{n}
Before: } _{k}       After: }_{k}
```

**Regex fix:** `([a-zA-Z\d\)\}])\s+_` → `\1_`

### Issue 3: OCR artifacts

```
Before: \#1\#matrix A          After: A
Before: \operatorname*{d e t}  After: \det
Before: \mathrm{m i n}           After: \min
Before: \mathrm{m a x}           After: \max
Before: \mathsf{x}               After: x
```

### Issue 4: Escaped ^ and _

```
Before: \^{T}        After: ^{T}
Before: \_           After: _
```

### Issue 5: $$ must be on its own line

```
Before: $$\mathbf{A}x = b$$
After:
$$
\mathbf{A}x = b
$$
```

### Issue 6: Extra spaces

```
Before: R^{n \times  1}    After: R^{n \times 1}
```

**Full Python fix script** (save as `fix_formulas.py` and run):

```python
import re
import glob
import os

def fix_formula_inner(formula):
    formula = re.sub(r'_\s+\{', '_{', formula)
    formula = re.sub(r'\^\s+\{', '^{', formula)
    formula = re.sub(r'([a-zA-Z\d\)])\s+_', r'\1_', formula)
    formula = re.sub(r'([a-zA-Z\d\)])\s+\^', r'\1^', formula)
    formula = re.sub(r'\}\s+_', r'}_', formula)
    formula = re.sub(r'\}\s+\^', r'}^', formula)
    formula = re.sub(r'\\operatorname\*\{d e t\}', r'\\det', formula)
    formula = re.sub(r'\\mathrm\{m i n\}', r'\\min', formula)
    formula = re.sub(r'\\mathrm\{m a x\}', r'\\max', formula)
    formula = re.sub(r'\\\^', '^', formula)
    formula = re.sub(r'\\_', '_', formula)
    formula = re.sub(r'\#1\#matrix\s*', '', formula)
    return formula

def fix_content(content):
    def fix_display_math(m):
        formula = fix_formula_inner(m.group(1).strip())
        return f'\n\n$$\n{formula}\n$$\n\n'
    content = re.sub(r'\$\$\s*(.+?)\s*\$\$', fix_display_math, content, flags=re.DOTALL)

    def fix_inline_math(m):
        formula = fix_formula_inner(m.group(1))
        return f'${formula}$'
    content = re.sub(r'(?<![\$])\$(?!\$)([^\$\n]+?)\$(?!\$)', fix_inline_math, content)
    return content

for f in glob.glob(r'**/*.md', recursive=True):
    if os.path.basename(f) == 'main.md': continue
    with open(f, 'r', encoding='utf-8') as fh:
        content = fh.read()
    with open(f, 'w', encoding='utf-8') as fh:
        fh.write(fix_content(content))
    print(f"Fixed: {os.path.basename(f)}")
```

---

## Step 5: Generate Self-Contained HTML

Convert the fixed Markdown into a **self-contained HTML file** with:

- **MathJax 3** for formula rendering (loaded from CDN)
- **Base64-embedded images** so the HTML works offline
- **Chinese typography** (Microsoft YaHei, A4-width layout)

**Why base64?** If you use relative paths like `![](./images/xxx.jpg)`, the images will break when you move the file or convert to PDF. Base64 embeds the image data directly in the HTML.

**Key snippet from the HTML generator:**

```python
import base64

def get_image_base64(image_path):
    with open(image_path, 'rb') as f:
        data = f.read()
    ext = os.path.splitext(image_path)[1].lower()
    mime = 'image/jpeg' if ext in ['.jpg', '.jpeg'] else 'image/png'
    return f"data:{mime};base64,{base64.b64encode(data).decode('ascii')}"

# In the HTML template:
# <img src="data:image/jpeg;base64,/9j/4AAQSkZJRg..." />
```

**MathJax configuration in the HTML `<head>`:**

```html
<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']],
    processEscapes: true
  }
};
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
```

---

## Step 6: Convert to PDF (The Critical Step)

![](./img/bad_demo.png)

**DO NOT use Chrome headless `--print-to-pdf` directly!** It won't wait for MathJax to render, so your formulas will be raw LaTeX code instead of beautiful math.

**The correct way: Use Playwright**

```python
from playwright.sync_api import sync_playwright

def wait_for_mathjax(page, timeout=30000):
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
    page.wait_for_timeout(2000)  # Extra 2s for CHTML to paint
    return True

def html_to_pdf(browser, html_path, pdf_path):
    file_url = "file:///" + html_path.replace("\\", "/")
    page = browser.new_page()
    page.goto(file_url, wait_until="networkidle", timeout=60000)
    wait_for_mathjax(page)  # <-- CRITICAL: wait for formulas!
    page.pdf(
        path=pdf_path,
        format="A4",
        print_background=True,
        margin={"top": "20mm", "bottom": "20mm", "left": "15mm", "right": "15mm"}
    )
    page.close()

# Batch process all HTML files
with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    for html in sorted(glob.glob(r'**/*.html', recursive=True)):
        pdf = html.replace('.html', '.pdf')
        html_to_pdf(browser, html, pdf)
    browser.close()
```

**Why Playwright works when Chrome headless fails:**

| Chrome headless | Playwright |
|-----------------|------------|
| `--print-to-pdf` fires immediately | `page.goto(wait_until="networkidle")` waits for CDN scripts |
| MathJax hasn't loaded yet | `page.wait_for_function()` waits for MathJax object |
| Formulas are raw LaTeX text | `MathJax.typesetPromise()` triggers rendering |
| No way to wait for JS | `page.wait_for_timeout(2000)` ensures CHTML paints |

---

## The Result: A Beautiful Chinese PDF

![](./img/good_result.png)

The final PDF features:

- **Perfectly rendered math formulas** — every $x_{k}$, $\mathbf{A}^{-1}$, and $\sum_{i=1}^{n}$ looks crisp
- **Chinese text** with English terms in parentheses for reference
- **All original images** preserved and properly positioned
- **Clean A4 layout** with proper margins and typography
- **Merged into a single document** using `pypdf`

---

## Merge All PDFs into One

```python
import glob
from pypdf import PdfWriter, PdfReader

pdfs = sorted(glob.glob(r'**/*.pdf', recursive=True))
writer = PdfWriter()

for pdf in pdfs:
    reader = PdfReader(pdf)
    for page in reader.pages:
        writer.add_page(page)

with open('Course_Lecture_Collection.pdf', 'wb') as f:
    writer.write(f)
```

---

## Project Structure

```
lecture-pipeline/
├── .trae/
│   └── skills/
│       └── lecture-pipeline/
│           └── SKILL.md          # Full SKILL definition with all scripts
├── README.md                     # This guide
├── img/
│   ├── former_picture.png        # Before: raw PPT
│   ├── somark_demo.png           # Step 1: SoMark parsing
│   ├── bad_demo.png              # Step 6: Why Chrome fails
│   └── good_result.png           # Final: beautiful PDF
└── (lecture directories)/
    ├── lecture_name/
    │   └── lecture_name/
    │       ├── images/
    │       ├── main.md            # SoMark raw output
    │       ├── 中文名.md           # Chinese translation
    │       ├── 中文名.html         # Self-contained HTML
    │       └── 中文名.pdf          # Final PDF
    └── 课程讲义合集.pdf            # Merged collection
```

---

## Dependencies

| Tool | Install | Purpose |
|------|---------|---------|
| SoMark SDK | `pip install somark` | Document parsing |
| Playwright | `pip install playwright && playwright install chromium` | HTML → PDF |
| pypdf | `pip install pypdf` | PDF merging |
| SoMark MCP | `npx -y somark-mcp` | MCP integration |

---

## Open Source Repository

![](./img/github_repo.png)

This entire pipeline is open-sourced! The SKILL definition, all script templates, and this guide are available on GitHub:

**[https://github.com/tjcty20051110/quickInformationSort4FinalExiamination](https://github.com/tjcty20051110/quickInformationSort4FinalExiamination)**

Feel free to fork, adapt, and improve it for your own lecture processing needs!

---

## Key Takeaways

1. **SoMark is the game-changer** — it turns unstructured PPTs into structured Markdown with LaTeX formulas, something no traditional OCR can do
2. **Playwright > Chrome headless** for PDF generation — always wait for MathJax to render before printing
3. **Base64 embed everything** — self-contained HTML means no broken image links
4. **Bilingual format** — Chinese learners get the best of both worlds

---

## Acknowledgments

- [SoMark](https://somark.tech/) — High-precision document parsing with 21 element types
- [MathJax](https://www.mathjax.org/) — The gold standard for web-based math rendering
- [Playwright](https://playwright.dev/) — Browser automation that actually waits for JS

## License

MIT
