---
name: browser-operator
description: Playwrightを使ってログインし、ブラウザ操作を代⾏するスキル（サブエージェント用）
---

# Browser Operator Skill

## 概要
El (司令塔) の代わりに、サブエージェントがブラウザを操作してログインし状態を維持するスキル。
ユーザーがブラウザを操作する必要は一切ない。

## 環境
- Python Playwright (hermes-agent venv)
- Google アカウント: yamaguchi@engroup-kids.com

## 手順
1. Playwright で Chromium を起動 (user-data-dir 指定でセッション保持)
2. Google ログインページへ遷移
3. メールアドレスとパスワードを入力（El が指定する）
4. ログイン完了後、目的のサイト（カレンダー、Gmail等）へアクセス
5. 操作が完了したらセッションを閉じず、次回のために状態を保持

## スクリプトの置き場所
~/.hermes/scripts/browser_login.py

## 注意事項
- 初回のみログイン作業が必要
- 2段階認証がオンになっている場合、El がユーザーにコードを確認する必要がある
- スクリーンショットは /tmp/browser_ss.png 等に保存する
- ユーザーに代わって操作する際は「El がやっておきました」と報告する
