<div align="center">

# 🚀 Bulk Instagram Account Creator API

### The fastest, most reliable way to create Instagram accounts at scale.

**Email & Phone signup · Auto OTP · 2FA · Profile setup · Proxy-aware · REST API**

[![API Docs](https://img.shields.io/badge/API-Docs-2ea44f?style=for-the-badge)](https://ig.ansori.pro/docs)
[![Telegram](https://img.shields.io/badge/Get_API_Key-Telegram-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ahmad_eliteadmin)
[![Status](https://img.shields.io/badge/status-Production_Ready-brightgreen?style=for-the-badge)](https://ig.ansori.pro/docs)
[![Latest](https://img.shields.io/badge/Updated-2026-blue?style=for-the-badge)](#-changelog)

</div>

---

## ✨ Why Choose Us

We don't just register accounts — we deliver **fully provisioned, ready-to-use Instagram accounts** with profile pictures, bios, gender, privacy, **two-factor authentication, and replay-ready session cookies** — all returned in a single JSON response.

| What you get | Most tools | **Our API** |
|---|:---:|:---:|
| Email + Phone signup | ✅ | ✅ |
| Auto OTP (Gmail / Outlook / Addy) | ⚠️ | ✅ |
| Profile pic + bio + gender + privacy | ⚠️ | ✅ |
| **TOTP 2FA enabled + key returned** | ❌ | ✅ |
| **Full session headers returned (replay-ready)** | ❌ | ✅ |
| SOCKS5 / Mobile 4G proxy support | ⚠️ | ✅ |
| Async task model (non-blocking) | ❌ | ✅ |
| Built-in credits + rate-limit guard | ❌ | ✅ |

---

## 🔥 Features at a Glance

### 🎯 Account Creation
- **Bulk creation** with no hard limit
- **EMAIL** and **PHONE** registration types
- **Auto username & full name** generation
- **18+ DOB validation** out of the box
- **Manual or auto-generated** username

### 🤖 End-to-End Automation
- 📸 **Profile picture** — random gendered image from a curated server-side library
- 📝 **Bio** — set any text, supports emojis & Unicode
- ⚧ **Gender** — male / female
- 🔒 **Account privacy** — private or public toggle
- 🔐 **2FA (TOTP)** — automatically enabled, with the TOTP key returned

### 🌐 Proxy-First Design
- **SOCKS5** proxies (`socks5://user:pass@host:port`)
- **Mobile 4G** proxies recommended for highest success
- Per-request proxy validation **before** any credit is spent

### 📦 Production-Grade API
- **Async task queue** — start a task, poll for status, never block
- **X-API-Key** authentication
- **Credit-based billing** with insufficient-funds errors (`402`)
- **Per-user & global concurrency caps** (`429`)
- **Retry logic** for transient Instagram errors
- **Detailed error messages** with response snippets for debugging

---

## 🚦 How It Works

```
┌─────────────────────┐    ┌──────────────────┐    ┌────────────────────┐
│ 1. POST /start      │ -> │ 2. GET /status   │ -> │ 3. POST /submit-otp│
│   (queues a task)   │    │   (poll until    │    │   (when EMAIL/SMS  │
│                     │    │    OTP_SENT)     │    │    code arrives)   │
└─────────────────────┘    └──────────────────┘    └────────────────────┘
                                                              │
                                                              ▼
                                                  ┌──────────────────────┐
                                                  │ 4. GET /status       │
                                                  │   COMPLETED          │
                                                  │  → totp_key          │
                                                  │  → account_details   │
                                                  │  → session headers   │
                                                  └──────────────────────┘
```

---

## 🧪 Sample Request — Start a Task

```http
POST /api/account-creation/start HTTP/1.1
Host: ig.ansori.pro
X-API-Key: sk_live_•••••••••••••••••••
Content-Type: application/json
```

```json
{
  "name": "Sarah Johnson",
  "username": "sarah.johnson92",
  "creation_type": "EMAIL",
  "creation_type_value": "sarah.johnson92@example.com",
  "dob": "1998-04-15",
  "gender": "female",
  "bio": "📸 Travel & coffee · NYC ☕",
  "set_profile_pic": true,
  "make_account_private": false,
  "enable_2fa": true,
  "password": "Str0ngP@ssw0rd!",
  "proxy": "socks5://user:pass@1.2.3.4:1080"
}
```

### ✅ Response — `200 OK`

```json
{
  "task_id": "9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0",
  "status": "QUEUED",
  "message": "Task queued. Use task_id to track status and submit OTP when status becomes OTP_SENT."
}
```

> 💡 **Tip:** Omit `username` to let our generator pick an available one based on the full name. Omit `enable_2fa` to default to `true`.

---

## 🔍 Sample Request — Poll Status

```http
GET /api/account-creation/9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0/status HTTP/1.1
Host: ig.ansori.pro
X-API-Key: sk_live_•••••••••••••••••••
```

### ⏳ Response while running

```json
{
  "task_id": "9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0",
  "status": "OTP_SENT",
  "attempts": 1,
  "max_attempts": 3,
  "error_message": null,
  "created_user_id": null,
  "session_id": null,
  "created_username": null,
  "enable_2fa": true,
  "totp_key": null,
  "account_details": null
}
```

### 🎉 Response when **COMPLETED**

```json
{
  "task_id": "9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0",
  "status": "COMPLETED",
  "attempts": 1,
  "max_attempts": 3,
  "error_message": null,
  "created_user_id": "73512345678",
  "session_id": "73512345678%3AAbCdEfGhIjKlMnOpQrStUv%3A19%3AAYg...",
  "created_username": "sarah.johnson92",
  "enable_2fa": true,
  "totp_key": "CLSE WS3F YSJU SD4N 5NAF N7GL SKC7 RM5A",
  "account_details": {
    "username": "sarah.johnson92",
    "password": "Str0ngP@ssw0rd!",
    "email": "sarah.johnson92@example.com",
    "fullname": "Sarah Johnson",
    "gender": "2",
    "birth": { "day": 15, "month": 4, "year": 1998 },
    "profile_url": "https://instagram.com/sarah.johnson92",
    "user_id": "73512345678",
    "2fa_key": "CLSE WS3F YSJU SD4N 5NAF N7GL SKC7 RM5A",
    "headers": {
      "session_id": "73512345678%3AAbCdEfGhIjKlMnOpQrStUv%3A19%3AAYg...",
      "ds_user_id": "73512345678",
      "mid": "aZpAWQALAAGbbLKz5xCsA44vUNA7",
      "lsd": "AdRPji_B6GfQtJHCS8Jc2iED2PM",
      "csrf_token": "NZMLFConurKVs3jowjztDCoSbnNXL8Fk",
      "datr": "WECaac61ba5-ZrRMLvI-2Plu",
      "ig_did": "A5E209DB-46C6-4739-A445-529EDE8A27FA",
      "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/137.0.0.0 Safari/537.36"
    }
  }
}
```

> 🔐 The `account_details.headers` block is **everything you need to log in or replay requests** — drop it straight into your own automation pipeline.

---

## 📲 Sample Request — Submit OTP

When status becomes `OTP_SENT` and you've received the code (email/SMS):

```http
POST /api/account-creation/9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0/submit-otp HTTP/1.1
Host: ig.ansori.pro
X-API-Key: sk_live_•••••••••••••••••••
Content-Type: application/json
```

```json
{ "otp_code": "284913" }
```

```json
{
  "task_id": "9b1f2e9a4f3c4f1abf7c1c6f2a51d3e0",
  "status": "OTP_SUBMIT_QUEUED",
  "message": "OTP submission queued. Check status endpoint for completion result."
}
```

---

## 💻 Quick-Start Snippets

<details>
<summary><b>cURL</b></summary>

```bash
curl -X POST https://ig.ansori.pro/api/account-creation/start \
  -H "X-API-Key: sk_live_•••" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Sarah Johnson",
    "creation_type": "EMAIL",
    "creation_type_value": "sarah.johnson92@example.com",
    "dob": "1998-04-15",
    "gender": "female",
    "set_profile_pic": true,
    "enable_2fa": true,
    "password": "Str0ngP@ssw0rd!",
    "proxy": "socks5://user:pass@1.2.3.4:1080"
  }'
```
</details>

<details>
<summary><b>Python (requests)</b></summary>

```python
import requests

API = "https://ig.ansori.pro/api"
HEADERS = {"X-API-Key": "sk_live_•••"}

r = requests.post(f"{API}/account-creation/start", headers=HEADERS, json={
    "name": "Sarah Johnson",
    "creation_type": "EMAIL",
    "creation_type_value": "sarah.johnson92@example.com",
    "dob": "1998-04-15",
    "gender": "female",
    "set_profile_pic": True,
    "enable_2fa": True,
    "password": "Str0ngP@ssw0rd!",
    "proxy": "socks5://user:pass@1.2.3.4:1080",
}).json()

task_id = r["task_id"]
status = requests.get(f"{API}/account-creation/{task_id}/status", headers=HEADERS).json()
print(status["totp_key"], status["account_details"])
```
</details>

<details>
<summary><b>Node.js (fetch)</b></summary>

```js
const API = "https://ig.ansori.pro/api";
const headers = { "X-API-Key": "sk_live_•••", "Content-Type": "application/json" };

const start = await fetch(`${API}/account-creation/start`, {
  method: "POST",
  headers,
  body: JSON.stringify({
    name: "Sarah Johnson",
    creation_type: "EMAIL",
    creation_type_value: "sarah.johnson92@example.com",
    dob: "1998-04-15",
    gender: "female",
    set_profile_pic: true,
    enable_2fa: true,
    password: "Str0ngP@ssw0rd!",
    proxy: "socks5://user:pass@1.2.3.4:1080",
  }),
}).then(r => r.json());

const status = await fetch(`${API}/account-creation/${start.task_id}/status`, { headers }).then(r => r.json());
console.log(status.totp_key, status.account_details);
```
</details>

---

## 📊 Task Lifecycle

| Status | Meaning |
|---|---|
| `QUEUED` | Accepted, waiting for a worker |
| `RUNNING` | Worker is performing the signup |
| `OTP_SENT` | OTP delivered — call `/submit-otp` |
| `OTP_SUBMIT_QUEUED` | OTP received, queued for confirmation |
| `OTP_SUBMITTING` | Confirming with Instagram |
| `COMPLETED` | ✅ Account ready — `account_details` is populated |
| `FAILED` | Error in `error_message`; credits refunded for enqueue failures |

---

## 🛡️ Built-in Safety Nets

- **402 Payment Required** — clear message when credits are too low; nothing is queued.
- **429 Too Many Requests** — per-user and global concurrency caps protect your accounts and our infra.
- **Retry budget** — every task retries transient Instagram errors up to `max_attempts` automatically.
- **Proxy pre-flight** — bad proxies are rejected at request time, not after burning credits.

---

## 💼 Use Cases

- 🏢 **Marketing agencies** managing dozens of brand accounts
- 📈 **Growth & SMM teams** seeding niche communities
- 🧪 **Researchers** studying platform behaviour
- 🧑‍💻 **Developers** integrating Instagram automation into their own SaaS

---

## 💸 Pricing & Credits

- Credit-based, **pay only for successful tasks**
- Failed-to-enqueue tasks are **automatically refunded**
- Volume discounts available — message us on Telegram

---

## 🔗 Get Started

<div align="center">

### 📚 [API Documentation](https://ig.ansori.pro/docs)

### 💬 [Get your API Key on Telegram](https://t.me/ahmad_eliteadmin)

</div>

---

## 🆕 Changelog

- **2026-04** — TOTP 2FA auto-enable + `totp_key` returned in status
- **2026-04** — Full `account_details` (cookies + headers) returned on completion
- **2026-04** — Updated to latest Instagram GraphQL endpoints
- **2026-04** — Improved retry & error reporting

---

## ❓ FAQ

<details>
<summary><b>Do you support phone-number signup?</b></summary>

Yes — set `creation_type: "PHONE"` and pass an international-format number in `creation_type_value`. SMS OTP is then submitted via `/submit-otp`.
</details>

<details>
<summary><b>What happens if I set <code>enable_2fa: false</code>?</b></summary>

The account is created normally and `totp_key` comes back as `null`. You can still enable 2FA later yourself using the returned session headers.
</details>

<details>
<summary><b>Can I bring my own profile pictures?</b></summary>

The current API uses a curated server-side library, with gender-aware selection when `gender` is provided. Custom image upload is on the roadmap — ping us on Telegram if you need it.
</details>

<details>
<summary><b>Are mobile-4G proxies really required?</b></summary>

Not strictly, but **strongly recommended**. Datacenter proxies see significantly higher friction at signup. Mobile 4G or residential SOCKS5 give the best success rates.
</details>

<details>
<summary><b>How do I poll without spamming?</b></summary>

A 3–5 second interval is plenty. Tasks typically reach `OTP_SENT` within seconds and `COMPLETED` within a minute after OTP submission.
</details>

---

## ⚠️ Disclaimer

This software is provided **for educational and research purposes only**. You are solely responsible for ensuring compliance with **Instagram's Terms of Service** and all applicable laws in your jurisdiction. We do not condone misuse, spam, or platform abuse.

---

<div align="center">

**Made with ❤️ for builders who ship.**

📩 [Contact on Telegram](https://t.me/ahmad_eliteadmin) · 📚 [API Docs](https://ig.ansori.pro/docs)

© 2026 Bulk Instagram Account Creator

</div>
