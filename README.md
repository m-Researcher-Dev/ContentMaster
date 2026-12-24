<div align="center">

<img src="assets/contentmaster-banner.svg" alt="ContentMaster project banner" width="100%">

</div>

<div align="center">

# 🤖 ContentMaster

**AI-assisted content creation and channel management for Rubika.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![AI](https://img.shields.io/badge/AI-OpenAI--compatible%20APIs-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com/)
[![Platform](https://img.shields.io/badge/Platform-Rubika-0F9D58?style=for-the-badge)](https://rubika.ir/)

</div>

---

## 🇬🇧 Overview

ContentMaster is a Rubika channel-management and content workflow project. It combines AI-assisted writing and image-generation workflows with channel administration, user quotas, subscriptions, and payment receipt review.

> **Repository note:** This public repository currently provides the project overview and documentation; it does not contain the application source code.

### ✨ Key Features

- **Channel management** — channel registration, administrator management, and channel-specific settings.
- **AI-assisted captions** — generate captions from text or forwarded media.
- **Image generation** — create images from text prompts through an OpenAI-compatible API.
- **Media workflow** — process forwarded media and prepare content for channel publishing.
- **Text editor** — improve spelling, punctuation, and readability.
- **Subscriptions and quotas** — free and paid usage plans with quota tracking.
- **Payment workflow** — receipt upload and manual administrator verification.
- **Administration** — usage statistics, payment review, broadcasts, and operational logs.
- **Persistent state** — multi-step interactions stored in SQLite.

### 🧱 Architecture

| Component | Implementation |
|---|---|
| Platform | Rubika |
| Bot framework | rubpy |
| Language | Python 3.10+ with asyncio |
| Database | SQLite with a custom thread-safe wrapper |
| AI integration | OpenAI-compatible text and image APIs |
| Scheduling | Asyncio tasks for quota resets and subscription expiry |
| Logging | Rotating file and console logging |

### 🔐 Configuration

Provide the following values through your deployment configuration:

- `BOT_TOKEN`
- `OPENAI_API_KEY` or the provider-specific API key
- `DEV_IDS`
- Payment and support details required by your deployment

Never commit real credentials, payment information, or private administrator identifiers.

### 🚀 Setup

Install the dependencies:

```bash
pip install rubpy openai beautifulsoup4
```

Configure the required environment and deployment values, then run:

```bash
python main.py
```

Exact deployment settings may vary with the Rubika bot API and AI provider versions.

### 🛡️ Security notes

- Keep API keys and bot tokens outside source control.
- Restrict administrator identifiers and payment verification privileges.
- Use parameterized SQL queries and review database backups.
- Verify provider data-handling and retention policies before processing user media.

---

## 🇮🇷 معرفی فارسی

**ContentMaster** یک ربات مدیریت کانال روبیکا و تولید محتوای هوشمند است. این پروژه قابلیت تولید کپشن با هوش مصنوعی، ساخت تصویر از متن، ویرایش نوشته‌ها، پردازش رسانه‌های ارسالی، مدیریت ادمین‌ها و کنترل اشتراک کاربران را ترکیب می‌کند.

### امکانات اصلی

- ثبت و مدیریت کانال‌ها و ادمین‌ها
- تولید کپشن با هوش مصنوعی
- ساخت تصویر از توضیحات متنی
- دریافت رسانه و آماده‌سازی محتوا برای انتشار
- ویراستار متن برای اصلاح نگارش و خوانایی
- پلن‌های رایگان و پولی و مدیریت سهمیه
- دریافت رسید و تأیید دستی پرداخت
- پنل مدیریتی، آمار و ارسال همگانی
- نگهداری وضعیت کاربران در SQLite

### فناوری‌ها

Python، asyncio، rubpy، SQLite و APIهای سازگار با OpenAI.

### راه‌اندازی

وابستگی‌ها را نصب کنید، تنظیمات ربات و سرویس هوش مصنوعی را در محیط اجرا وارد کنید و سپس `python main.py` را اجرا کنید. توکن‌ها، اطلاعات پرداخت و شناسه‌های خصوصی مدیران نباید در مخزن عمومی قرار بگیرند.

---

<div align="center">

*Create better content. Manage channels with less friction.*

</div>


---

## License

No open-source license is currently provided in this repository. Please contact the author before reusing, modifying, or redistributing the project.
