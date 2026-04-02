---
name: himalaya
description: CLI to manage emails via IMAP/SMTP. Use himalaya to list, read, write, reply, forward, search, and organize emails from the terminal. Supports multiple accounts and message composition with MML (MIME Meta Language).
version: 1.1.0
author: community
license: MIT
metadata:
  hermes:
    tags: [Email, IMAP, SMTP, CLI, Communication]
    homepage: https://github.com/pimalaya/himalaya
prerequisites:
  commands: [himalaya]
---

# Himalaya Email CLI

Himalaya is a CLI email client that lets you manage emails from the terminal using IMAP, SMTP, Notmuch, or Sendmail backends.

## References

- `references/configuration.md` (config file setup + IMAP/SMTP authentication)
- `references/message-composition.md` (MML syntax for composing emails)

## Prerequisites

1. Himalaya CLI installed (`himalaya --version` to verify)
2. A configuration file at `~/.config/himalaya/config.toml`
3. IMAP/SMTP credentials configured (password stored securely)

### Installation

```bash
brew install himalaya  # macOS
```

## ⚠️ CRITICAL KNOWN ISSUES

### `message send` CRASHES with Attachments in v1.2.0

**himalaya v1.2.0 panics** ("index out of bounds: the len is 0 but the index is 0" at mail-parser-0.9.4) when sending MIME messages with attachments via `himalaya message send`. Even plain messages can crash.

**Workaround: Use Gmail REST API directly for sending**

If OAuth2 is configured, send via Gmail API instead:

```python
import base64, json, urllib.request
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.mime.base import MIMEBase
from email import encoders, utils
import os

# Load OAuth2 token
with open(os.path.expanduser('~/.config/himalaya/secrets/gmail_oauth2_yamaguchi.json')) as f:
    tokens = json.load(f)

msg = MIMEMultipart()
msg['From'] = '"山口 裕功" <yamaguchi@engroup-kids.com>'
msg['To'] = 'sakuraseki0@gmail.com'
msg['Subject'] = '件名'
msg.attach(MIMEText('本文', 'plain', 'utf-8'))

# Add attachment if needed
with open('/path/to/file.pdf', 'rb') as f:
    part = MIMEBase('application', 'octet-stream')
    part.set_payload(f.read())
    encoders.encode_base64(part)
    part.add_header('Content-Disposition', 'attachment', filename='file.pdf')
    msg.attach(part)

# Base64url encode for Gmail API
raw = base64.urlsafe_b64encode(msg.as_bytes()).decode()
payload = json.dumps({"message": {"raw": raw}}).encode()

url = "https://gmail.googleapis.com/gmail/v1/users/me/drafts"  # Use /messages/send to send directly
req = urllib.request.Request(url, data=payload,
    headers={"Authorization": f"Bearer {tokens['access_token']}", "Content-Type": "application/json"},
    method="POST")
with urllib.request.urlopen(req, timeout=30) as resp:
    result = json.loads(resp.read())
    print(f"Message ID: {result.get('id')}")
```

### Python `subprocess.run` with pipes is unreliable

Commands using `cmd | head -n` or `cmd | grep` within `subprocess.run()` are often blocked by security scanners (MEDIUM/HIGH) or fail silently. Use `execute_code` tool for Python or direct `terminal` calls instead.

### Python `imaplib` cannot authenticate with Gmail App Passwords

Direct Python `imaplib.IMAP4_SSL(...).login()` fails with Gmail even with valid App Passwords ("Application-specific password required"). OAuth2 is required for programmatic access. himalaya handles this differently and can work with password auth.

### Always verify the authenticated Gmail account

OAuth2 consent can silently authorize the wrong Gmail account (e.g., `brave.soldier11@gmail.com` instead of `yamaguchi@engroup-kids.com`). ALWAYS verify:

```python
import json, urllib.request, os
with open(os.path.expanduser('~/.config/himalaya/secrets/gmail_oauth2.json')) as f:
    tokens = json.load(f)
url = "https://gmail.googleapis.com/gmail/v1/users/me/profile"
req = urllib.request.Request(url, headers={"Authorization": f"Bearer {tokens['access_token']}"})
with urllib.request.urlopen(req, timeout=10) as resp:
    info = json.loads(resp.read())
    print(f"Account: {info['emailAddress']}")
```

## Setup

See `references/setup.md` for Gmail OAuth2 setup workflow.

## Common Operations

### List Folders

```bash
himalaya folder list -a gmail
```

### List Emails

```bash
himalaya envelope list -a gmail -f "INBOX" -p 1 -s 20
```

### Read an Email

```bash
himalaya message read -a gmail -f "[Gmail]/送信済みメール" 983
```

This returns From, To, Subject, and body. Takes ~3 seconds per message.

### Move/Copy Emails

**⚠️ CRITICAL: Correct syntax is `himalaya message move -a <account> <TARGET_FOLDER> <ID>...`**
There is NO `-t` or `-f` flag for this command.

```bash
# Move email ID 7560 to "不要" folder
himalaya message move -a gmail "不要" 7560

# Move multiple at once
himalaya message move -a gmail "不要" 7560 7561 7562
```

Copy:
```bash
himalaya message copy -a gmail "Archive" 983
```

### Delete an Email

```bash
himalaya message delete -a gmail 983
```

### Flag Management

```bash
himalaya flag add -a gmail 983 --flag seen
himalaya flag remove -a gmail 983 --flag seen
```

## Multiple Accounts

All himalaya v1.2.0 commands support `-a <account_name>` where the name matches `[accounts.<name>]` in config.toml.

```bash
himalaya envelope list -a gmail -f "INBOX"
himalaya envelope list -a onamae -f "INBOX"
himalaya message read -a gmail 983
himalaya message move -a onamae "不要" 1337
```

## Searching Email Body Content

himalaya v1.2.0 does NOT have a `search` subcommand. To search body content:

```python
# 1. Get envelope IDs
result = subprocess.run(
    'himalaya envelope list -a gmail -f "[Gmail]/送信済みメール" -p 1 -s 50 2>/dev/null',
    shell=True, capture_output=True, text=True, timeout=60
)
# Parse IDs from table output: grep '^| [0-9]' | awk -F'|' '{gsub(/ /,"",$2); print $2}'

# 2. For each ID, read message and grep
r = subprocess.run(
    f'himalaya message read -a gmail -f "[Gmail]/送信済みメール" {eid} 2>/dev/null',
    shell=True, capture_output=True, text=True, timeout=15
)
if 'keyword' in r.stdout:
    # Found — extract relevant lines
```

**Use `concurrent.futures.ThreadPoolExecutor`** to parallelize reads (8 workers). Each read takes ~3 seconds, so 100 emails = ~40 seconds with 8 workers vs 5 minutes sequential.

## Gmail OAuth2 Setup (for sending)

See `references/setup.md` for the complete workflow:
1. Google Cloud Console → OAuth 2.0 Client ID + Secret
2. Generate authorization URL → Get code from browser
3. Exchange code for tokens via token endpoint
4. Store tokens in `~/.config/himalaya/secrets/gmail_oauth2.json`
5. Verify account matches expected email before sending
6. Test user must be added in Google Cloud Console for non-public apps

## ⚠️ Pitfalls & Gotchas

- **DO NOT use `himalaya account configure`** — Interactive wizard fails in PTY/background mode. Always create config manually with `write_file`.
- **DO NOT use `-t` flag with `message move`** — No such flag exists. Correct: `himalaya message move -a <account> <TARGET_FOLDER> <ID>...`
- **DO NOT use `-f` flag with `message move`** — Message move operates on the default (INBOX) or use `-a`. The `-f` flag has no effect on move.
- **`himalaya message send` is broken** for attachments in v1.2.0. Use Gmail API directly instead.
- **Gmail OAuth2 app must have test users added** — "Testing" mode in Google Cloud means only listed users can authenticate.
- **Python `subprocess.run` with pipes often blocked** — Use `execute_code` or direct `terminal` calls.
- **Always verify authenticated Gmail account** — OAuth2 can authorize wrong account.
- **Gmail `move` command syntax**: `himalaya message move -a <account> "<FOLDER_NAME>" <ID>` (no -f or -t flags).
- **Token path for yamaguchi account**: `~/.config/himalaya/secrets/gmail_oauth2_yamaguchi.json` (not the base `gmail_oauth2.json`).