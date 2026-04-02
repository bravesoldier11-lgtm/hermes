---
name: receipt-to-excel
description: Workflow for processing receipt PDFs and entering data into specific Excel templates.
---

# Receipt to Excel Workflow

## Context
Process receipt PDFs provided by the user and enter data into an Excel file according to specific column rules and formatting.

## Environment Setup (Crucial)
- **Python Library Path**: `sys.path.insert(0, os.path.expanduser("~/Library/Python/3.9/lib/python/site-packages"))` must be used to import `openpyxl`.
- **Libraries**:
  - `pip3 install openpyxl pypdf PyMuPDF -q`
  - Use `fitz` (PyMuPDF) to convert PDF to images if text extraction fails (common for scanned receipts).
  - Use `vision_analyze` on extracted images to get receipt details.

## Excel Column Mapping
- **B列**: Date (**YYYY/MM/DD** format with slashes, NO hyphens).
- **C列**: Issuer (Company/Store Name).
- **D列**: Content (Concise: "駐車料金", "印紙代", etc. No details).
- **E列**: Amount (Total value).
- **F列**: Tax Rate ("10%" or "免税").
- **G列**: Invoice Number ("Tあり" if registration number exists on receipt, "Tなし" if not).
- **P列**: Date.
- **E37**: Sum formula `=SUM(E8:E100)` (Verify the range with the user if unsure, typically cover all input rows).

## Workflow Steps
1. **Input**: User provides PDF(s) and Excel file (or specifies path).
2. **Analyze**:
   - Convert PDF pages to images using `fitz`.
   - Run `vision_analyze` on each page to extract details.
3. **Update Excel**:
   - Write data row by row.
   - Check for registration numbers (13 digits usually) to determine G列 "Tあり/なし".
   - Apply specific formatting (Slashes for dates).
4. **Output**:
   - Save file to `~/Documents/[Filename]_updated.xlsx`.
   - **Return file to chat**: Use `MEDIA:/absolute/path/to/file`.

## Pitfalls
- Do NOT return the file path only; always send the actual file via `MEDIA:`.
- Do NOT forget the `sys.path.insert` or imports will fail in some environments.
- Check the "Sum" cell location; user often requests it at the bottom of the list (e.g., E37).