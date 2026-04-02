---
name: "vision-browser-agent"
description: "Web ブラウザを画像認識 (qwen3-vl:2b) と自動操作 (Playwright) で制御するスキル"
category: "autonomous-ai-agents"
---

# Vision Browser Agent Skill

## 概要
サブエージェントがブラウザ上の操作を行うためのスキル。「司令塔エル」からの指示を受け、ローカルの `qwen3-vl:2b` を使って画面を認識し、Playwright を使って操作する。

## 環境要件
- Ollama (`qwen3-vl:2b`)
- Playwright (`pip install playwright`, `playwright install chromium`)

## 基本フロー
1. **画面のスクリーンショット取得**: 現在のブラウザ画面を画像として保存。
2. **画像認識**: `qwen3-vl:2b` に「次はどこをクリックすればいいか」「どの項目に何を入力すべきか」を質問（画像付き）。
3. **操作実行**: Playwright を使い、クリックまたはフォーム入力。
4. **完了確認**: 結果を「司令塔エル」に報告。

## よく使う操作コマンド例
```python
# スクリーンショット取得 (例)
browser_context.page.screenshot(path="/tmp/browser_view.png")

# Ollama で画像認識 (Vision)
# ollama run qwen3-vl:2b "以下の画像でログインボタンがどこにあるか、XY座標を教えて" --image /tmp/browser_view.png

# Playwright での操作
# from playwright.sync_api import sync_playwright
# ...クリック、入力などの操作...
```

## 注意事项
- 画面が描画されるまで適宜 `page.wait_for_timeout(1000)` などでウェイトを入れる。
- エラーが発生した場合のスクリーンショットも必ず撮影して報告する。
- ユーザーのログイン済みブラウザ（Chrome など）に接続する場合は、`--remote-debugging-port` を使用して既存セッションにアタッチする手法をとる。
