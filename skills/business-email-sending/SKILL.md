---
name: business-email-sending
description: Gmail・お名前.comのメール送受信ルール
version: 2.0.0
---

# Business Email & Sending Rules

## 概要
Gmail REST API + OAuth2を使用してメールを送受信する。

## ⚠️ 重要：Himalaya CLIの送信は使わない
`himalaya message send` はメールパーサーのbug（index out of bounds）でクラッシュする。**絶対に使わない**。
Himalayaはメールの閲覧（`message read`、`envelope list`）にのみ使用可能。

## 認証方式
- **OAuth2認証**（Gmail REST API経由）
- クライアント情報：`~/.config/himalaya/config.toml`
- OAuth2トークン（yamaguchi@engroup-kids.com）：`~/.config/himalaya/secrets/gmail_oauth2_yamaguchi.json`
- OAuth2トークン（brave.soldier11@gmail.com）：`~/.config/himalaya/secrets/gmail_oauth2.json`（旧・使用不可）
- 送信はPython + Gmail REST API のみで実行する

## 署名情報
```
山口 裕功（やまぐち ひろかず）
宅地建物取引士 / 賃貸不動産経営管理士
〒251-0052
藤沢市藤沢571－7 フジビル3階
株式会社縁グループ 不動産部 
携帯：080-3444-4482
mail: yamaguchi@engroup-kids.com
LINE ID: soldier11
```

## 送信の必須ルール
1. 送信前に必ず**下書きを表示**し、ユーザーの許可を求める。
2. 署名は**自動的に付加**する。
3. 宛先、件名、宛名、本文を記載して確認を仰ぐ。
4. ユーザーのOKが出た後にのみ送信する。

## 送信手順（Gmail REST API）

```python
import base64, json, urllib.request, os
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.base import MIMEBase
from email import encoders, utils

# OAuth2トークン読み込み
with open(os.path.expanduser('~/.config/himalaya/secrets/gmail_oauth2_yamaguchi.json')) as f:
    tokens = json.load(f)
access_token = tokens['access_token']

# MIMEメッセージ作成
msg = MIMEMultipart()
msg['From'] = '"山口 裕功" <yamaguchi@engroup-kids.com>'
msg['To'] = 'sakuraseki0@gmail.com'  # 日本語名は入れない（Invalid To headerエラー）
msg['Subject'] = '件名'
msg['Date'] = utils.formatdate(localtime=True)
msg['Message-ID'] = utils.make_msgid()

msg.attach(MIMEText(本文, 'plain', 'utf-8'))

# 添付ファイル
with open(pdf_path, 'rb') as f:
    part = MIMEBase('application', 'octet-stream')
    part.set_payload(f.read())
    encoders.encode_base64(part)
    part.add_header('Content-Disposition', 'attachment', filename=filename)
    msg.attach(part)

# Base64urlエンコード + Gmail API送信
raw = base64.urlsafe_b64encode(msg.as_bytes()).decode()
payload = json.dumps({"raw": raw}).encode()

req = urllib.request.Request(
    "https://gmail.googleapis.com/gmail/v1/users/me/messages/send",
    data=payload,
    headers={"Authorization": f"Bearer {access_token}", "Content-Type": "application/json"},
    method="POST"
)
with urllib.request.urlopen(req, timeout=30) as resp:
    result = json.loads(resp.read())
```

## 重要注意点
- `msg['To']` に日本語名（`"会社名 様" <email>`）を入れると `Invalid To header` エラーになる。**メールアドレスのみ**にする
- `msg['Subject']` はBase64エンコード形式でもAPIが受け付ける
- 添付ファイル名は日本語でも問題ない
