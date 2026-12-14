# LedgerClean

One-click Excel ledger cleaner for wastewater plants — multi-sheet, bilingual, format-preserving, fully offline. Files stay on your device.

**Live demo:** https://deluxe-pika-b4423e.netlify.app

## Why

Plant ledgers are messy in predictable ways: title rows, multi-level headers, unit rows, summary rows at the bottom, empty rows in the middle, duplicate dates, and `#DIV/0!` errors hiding in formulas. Cleaning them by hand takes hours, and generic Excel tools break the original formatting.

LedgerClean cleans a real ledger in one click, without breaking what already works.

## What it does

- **Multi-sheet cleaning** — cleans all sheets at once, not just the first one
- **Smart structure detection** — automatically finds the title row, multi-level headers, unit row, data area, and summary area
- **Format-preserving export** — downloads a separate `-cleaned.xlsx` copy that keeps colors, fonts, borders, column widths, merged cells, and formulas. The original file is never overwritten
- **Clear warnings, no silent fixes** — flags year mismatches, duplicate dates, and `#DIV/0!` errors with original cell addresses. Dates are never auto-corrected or deduplicated, and error formulas are kept, not deleted
- **Explicit download scope** — the button says "Download all sheets", with a short change summary before downloading (added in v2 from tester feedback)
- **Bilingual** — Chinese and English interface and header recognition
- **Fully offline** — files are processed locally in your browser and never uploaded. Your ledger data stays on your device

## How to use

1. Open the live demo, or download `index.html` and open it in your browser
2. Click **Load sample** to try it with the included `complex-ledger.xlsx`, or upload your own `.xlsx` ledger
3. Check the detected structure and warnings
4. Click **Clean all sheets**, review the change summary, then **Download all sheets (-cleaned.xlsx)**

## Sample

`complex-ledger.xlsx` is a synthetic sample ledger (January, February, March, and a summary sheet) with empty rows, a year mismatch, duplicate dates, and `#DIV/0!` errors built in, so you can see exactly what the warnings look like. No real plant data is included in this repository.

## Built for

Researchers and students in wastewater treatment who work with daily production ledgers — but the cleaning logic is general and works for other multi-sheet, multi-header Excel ledgers too.

## 中文说明

LedgerClean 是一个面向污水厂台账的一键 Excel 清洗工具：多工作表一起清洗，自动识别标题行、多级表头、单位行、数据区和汇总区；导出时保留颜色、字体、边框、列宽、合并单元格和公式，下载的是带 `-cleaned` 后缀的新文件，不覆盖原文件；年份不一致、重复日期、`#DIV/0!` 只警告不自动修改，并标出原始单元格位置；中英文界面可切换；完全离线，文件只在本地浏览器处理，不上传，保护台账隐私。
