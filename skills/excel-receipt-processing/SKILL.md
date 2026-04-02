---
name: excel-receipt-processing
description: PDF領収書をExcelに転記するルール
version: 1.0.0
---

# Excel PDF Receipt Processing

## 概要
PDFまたは画像の領収書を読み取り、指定されたExcelフォーマットに転記する。

## 環境設定
- **ツール**: Python `openpyxl`（直接ファイル書き換え）
- **必須**: `sys.path.insert(0, os.path.expanduser("~/Library/Python/3.9/lib/python/site-packages"))`
- **PDF解析**: PyMuPDF (`fitz`) でページを画像化 → `vision_analyze` で文字認識

## 列の定義と入力ルール
- **B列（日付）**: `YYYY/MM/DD`（スラッシュ区切り）
- **C列（相手先）**: 発行店舗名そのまま
- **D列（内容）**: 簡潔に（例：「駐車料金」「印紙代」）。詳細な品目は不要。
- **E列（金額）**: 領収書の合計値
- **F列（税率）**:
  - 駐車場代など → `10%`
  - 印紙代など → `非課税`
- **G列（インボイス）**:
  - 登録番号（13桁Tナンバー）あり → `Tあり`
  - なし → `Tなし`
- **P列**: 日付（B列と同じ）
- **E37（合計）**: 合計計算式を入れる

## 完了後の処理
1. 計算式 `=SUM(E5:E13)` (範囲変更指示に従う) をE37に設定
2. ファイルを `~/Documents/` に保存
3. 最終成果物は **`MEDIA:<filepath>`** を使い、チャットにファイル添付して返信する。