---
name: excel-document-automation
description: Automate data extraction from PDFs (text-based or scanned) into Excel spreadsheets, and general Excel manipulation.
---

# Excel & PDF Automation

Use Python (`openpyxl`, `pypdf`) via the `terminal` tool to extract data from documents and update spreadsheets.

## Prerequisites

Ensure libraries are installed on the host environment:
```bash
pip3 install openpyxl pypdf
```

## Execution Environment (macOS)

**Use `terminal` instead of `execute_code`.**
The `execute_code` sandbox is isolated and cannot use host-installed libraries like `openpyxl`. Always use `terminal`.

**Critical: Library Path Fix**
pip3 on macOS installs to user site-packages (`~/Library/Python/3.9/lib/python/site-packages`), which is NOT in the default Python path for scripts. Every script MUST include this at the top:

```python
site = os.path.expanduser("~/Library/Python/3.9/lib/python/site-packages")
if os.path.exists(site):
    sys.path.insert(0, site)
```

## Common Workflows

### 1. Extract PDF Text and Update Excel Cell

Use this workflow when a user provides a PDF (e.g., a receipt, Suica statement, or invoice) and wants specific data entered into an Excel template.

```python
#!/usr/bin/env python3
# Save to /tmp/process.py
import sys, os, shutil

site = os.path.expanduser("~/Library/Python/3.9/lib/python/site-packages")
if os.path.exists(site): sys.path.insert(0, site)

from pypdf import PdfReader
from openpyxl import load_workbook

# 1. Extract Text
reader = PdfReader("path/to/document.pdf")
text = "".join(page.extract_text() for page in reader.pages)

# 2. Parse Data
# (Insert parsing logic here, e.g., regex to find "Total: 1000")
total_cost = 1000 

# 3. Update Excel
wb = load_workbook("path/to/template.xlsx")
ws = wb.active
ws['E5'] = total_cost
wb.save("path/to/template.xlsx")

# 4. SAVE TO USER VISIBLE LOCATION
# Files in ~/.hermes/cache are hidden. Always copy the result to ~/Documents.
shutil.copy("path/to/template.xlsx", os.path.expanduser("~/Documents/Updated_Template.xlsx"))
```

Run via terminal:
```bash
python3 /tmp/process.py
```

### 2. Handling Image-Based PDFs / Scanned Receipts

If PDF pages are scanned images (pypdf returns little or no text):
1. Install PyMuPDF: `pip3 install PyMuPDF`
2. Convert PDF pages to images using PyMuPDF:
```python
import fitz
doc = fitz.open(pdf_path)
for i, page in enumerate(doc):
    pix = page.get_pixmap(dpi=200)
    pix.save(f"/tmp/pdf_pages/page_{i+1}.png")
```
3. Use `vision_analyze` on each page image to extract structured data (store name, amount, date, items).
4. Use Python + openpyxl to write the extracted values to Excel.

**For multi-receipt PDFs**: Extract all pages, parse each with vision_analyze, then write all rows to Excel in one script. Match the existing row format (column order, date format, tax category labels like "課税"/"非課税", etc.) by reading the header and sample rows first.

## Pitfalls
- `ModuleNotFoundError`: Always run `pip3 install openpyxl pypdf` first if the script fails.
- `Resource deadlock avoided`: On macOS, avoid writing directly to `~/Library/CloudStorage/GoogleDrive-*`. Use local paths and sync via app.
- `Data Validation extension`: `openpyxl` may warn about unsupported data validation. This is usually harmless.
- File Visibility: The user cannot easily see files in `~/.hermes/cache/`. Always move the final Excel file to `~/Documents/`.
