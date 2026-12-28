<div align="center">

<img src="banner.svg" alt="TS3 Music Bot by Mahyar" width="100%">

</div>

<div dir="rtl" align="center">

# TS3 Music Bot

**ربات موزیک TeamSpeak 3 — آمادهٔ اجرا روی Railway**

پخش موسیقی، رادیو و SoundCloud داخل کانال‌های TeamSpeak؛ فقط با چند دستور چت. 🎶

</div>

<div align="center">

![TeamSpeak](https://img.shields.io/badge/TeamSpeak-3-2580C3?style=for-the-badge&logo=teamspeak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)
![SoundCloud](https://img.shields.io/badge/SoundCloud-search-FF5500?style=for-the-badge&logo=soundcloud&logoColor=white)

![.NET](https://img.shields.io/badge/Core-TS3AudioBot-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![yt-dlp](https://img.shields.io/badge/Downloader-yt--dlp-FF0000?style=for-the-badge)

</div>

<div dir="rtl">

## 🎧 معرفی

این بات مثل یک عضو معمولی به کانال سرور TeamSpeak 3 شما می‌پیوندد و موسیقی پخش می‌کند؛ کافی است در چت سرور برایش دستور بفرستید. هستهٔ آن بر پایهٔ پروژهٔ متن‌باز [TS3AudioBot](https://github.com/Splamy/TS3AudioBot) است و با [yt-dlp](https://github.com/yt-dlp/yt-dlp) جستجو و دانلود را انجام می‌دهد. همه‌چیز با Docker بسته‌بندی شده و طوری تنظیم شده که فقط با چند متغیر محیطی، مستقیم روی [Railway](https://railway.com) بالا بیاید. مدیریت بات هم از چت با دستورها انجام می‌شود و هم از پنل مدیریت تحت وب.

## ✨ امکانات

| | امکان | توضیح |
|:---:|---|---|
| 📻 | پخش رادیو، استریم و لینک مستقیم | هر لینک یا استریمی را با `‎!play‎` در کانال پخش می‌کند |
| 🔎 | جستجو در SoundCloud | با `‎!sc‎` نام آهنگ را جستجو و همان‌جا پخش می‌کند |
| 📂 | ساخت و مدیریت پلی‌لیست | با `‎!list‎` پلی‌لیست بسازید، آهنگ اضافه کنید و پخش کنید |
| 🖥️ | پنل مدیریت تحت وب | توکن ورود را با `‎!api token‎` در پیام خصوصی می‌گیرید |
| 🛡️ | سطح دسترسی جدا | دستورهای مدیریتی فقط برای ادمین است |

## 🚀 راه‌اندازی روی Railway

1. **Fork** — این ریپو را روی GitHub فورک کنید.
2. **ساخت پروژه** — در [Railway](https://railway.com) بزنید: **New Project ← Deploy from GitHub repo** و همین ریپو را انتخاب کنید.
3. **متغیرها** — متغیرهای جدول بخش ⚙️ را در بخش **Variables** وارد کنید.
4. **Volume** — یک **Volume** با مسیر `‎/data‎` به سرویس وصل کنید.
5. **دامنه** — از **Settings ← Networking** گزینهٔ **Generate Domain** را بزنید تا پنل وب در دسترس شود.

> [!NOTE]
> مرحلهٔ ۴ را جا نیندازید؛ فایل تنظیمات بات در مسیر `‎/data‎` ذخیره می‌شود.

## ⚙️ متغیرها

| نام | توضیح | ضروری |
|---|---|:---:|
| `TS_ADDRESS` | آدرس سرور به شکل `host:port` | ✅ |
| `ADMIN_UID` | Unique ID ادمین | ✅ |
| `BOT_NAME` | نام بات | ➖ |
| `TS_CHANNEL` | کانال پیش‌فرض | ➖ |
| `TS_PASSWORD` | رمز سرور | ➖ |

> [!IMPORTANT]
> بات بعد از اولین اجرا تنظیمات را در `‎/data/bots/default/bot.toml‎` ذخیره می‌کند. برای تغییر آدرس، نام، کانال یا رمز بعد از اولین اجرا، این فایل را حذف کنید تا بات با مقادیر جدید دوباره ساخته شود.

## 🎮 دستورها

| دستور | کاربرد | دسترسی |
|---|---|:---:|
| `‎!play <link>‎` | پخش لینک یا استریم | 👥 همه |
| `‎!sc <name>‎` | جستجو در SoundCloud | 👥 همه |
| `‎!pause‎` · `‎!stop‎` | توقف پخش | 👥 همه |
| `‎!next‎` · `‎!previous‎` | آهنگ بعدی و قبلی | 👥 همه |
| `‎!volume 40‎` | تنظیم صدا | 👥 همه |
| `‎!list play <name>‎` | پخش پلی‌لیست | 👥 همه |
| `‎!list create <name>‎` | ساخت پلی‌لیست | 🛡️ ادمین |
| `‎!list add <name> <link>‎` | افزودن به پلی‌لیست | 🛡️ ادمین |
| `‎!api token‎` | توکن ورود به پنل (در پیام خصوصی) | 🛡️ ادمین |

## 🧩 ساختار پروژه

</div>

```
├── Dockerfile   # ساخت ایمیج
├── start.sh     # تنظیمات و اجرا
├── Sc.cs        # دستور !sc
├── banner.svg   # بنر متحرک
└── README.md
```

<div dir="rtl">

## 🩺 رفع مشکل

<details>
<summary><b>دستور <code>‎!sc‎</code> شناخته نمی‌شود</b></summary>
<br>

یک بار `‎!plugin load 0‎` بزنید تا افزونه جستجوی SoundCloud لود شود.

</details>

<details>
<summary><b>بات وصل نمی‌شود</b></summary>
<br>

بخش **Deploy Logs** را در Railway بررسی کنید و مطمئن شوید `TS_ADDRESS` و `ADMIN_UID` را درست وارد کرده‌اید.

</details>

## 🙏 قدردانی

این پروژه روی شانهٔ غول‌های متن‌باز ساخته شده:

- [TS3AudioBot](https://github.com/Splamy/TS3AudioBot) اثر Splamy — هستهٔ پخش موسیقی (مجوز OSL-3.0)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — جستجو و دانلود

</div>

<div dir="rtl" align="center">

⭐ اگر این پروژه به کارت آمد، یک ستاره بده!

**ساخته‌شده با ❤️ توسط Mahyar**

</div>
