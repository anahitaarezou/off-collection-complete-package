# 📘 راهنمای جامع نصب و راه‌اندازی
## Off Collection - AI Assistant Package

**نسخه:** 2.0  
**آخرین بروزرسانی:** 2024  
**سطح مهارت:** مبتدی تا پیشرفته

---

## 📋 فهرست مطالب

1. [پیش‌نیازها](#پیش-نیازها)
2. [راه‌اندازی ربات AI](#راه-اندازی-ربات-ai)
3. [نصب ابزارهای Python](#نصب-ابزارهای-python)
4. [تنظیمات WordPress](#تنظیمات-wordpress)
5. [استفاده از ایجنت‌ها](#استفاده-از-ایجنت-ها)
6. [حل مشکلات](#حل-مشکلات)
7. [بهترین شیوه‌ها](#بهترین-شیوه-ها)

---

## 🎯 پیش‌نیازها

### نرم‌افزارهای مورد نیاز

| نرم‌افزار | نسخه | توضیحات | لینک دانلود |
|---|---|---|---|
| **Python** | 3.8+ | برای اسکریپت‌های پردازش تصویر | [python.org](https://python.org) |
| **pip** | latest | مدیر بسته Python | همراه Python نصب می‌شود |
| **Git** | latest | اختیاری، برای مدیریت نسخه | [git-scm.com](https://git-scm.com) |
| **Code Editor** | - | VS Code, Sublime, یا Notepad++ | [code.visualstudio.com](https://code.visualstudio.com) |

### دسترسی‌ها
- دسترسی به ChatGPT یا Claude.
- دسترسی Admin به WordPress.
- دسترسی FTP یا File Manager.
- اتصال اینترنت پایدار.

### دانش فنی پایه

#### مبتدی
- باز کردن Terminal / Command Prompt
- کپی و پیست کردن دستورات
- آپلود فایل به سرور

#### متوسط
- آشنایی با WordPress
- مفاهیم پایه SEO
- کار با Excel

#### پیشرفته
- Python
- PHP
- Git

---

## 🤖 راه‌اندازی ربات AI

### برای ChatGPT
1. وارد ChatGPT شوید.
2. به Settings → Personalization → Custom Instructions بروید.
3. محتوای `MAIN_PROMPT.md` را کپی کنید.
4. آن را در بخش دستورالعمل اصلی پیست کنید.
5. ذخیره کنید.

### برای Claude
1. وارد Claude شوید.
2. یک Project جدید با نام `Off Collection` بسازید.
3. محتوای `MAIN_PROMPT.md` را در Project Instructions قرار دهید.
4. ذخیره و شروع کنید.

---

## 🐍 نصب ابزارهای Python

### ساخت محیط مجازی
استفاده از `venv` برای جدا نگه داشتن وابستگی‌های پروژه توصیه می‌شود. این کار از تداخل پکیج‌ها با پروژه‌های دیگر جلوگیری می‌کند و محیط را قابل بازتولید نگه می‌دارد. [web:76][web:74]

```bash
cd scripts
python -m venv venv
```

### فعال‌سازی محیط مجازی

#### Windows
```cmd
venv\Scripts\activate
```

#### Mac / Linux
```bash
source venv/bin/activate
```

### نصب وابستگی‌ها
```bash
pip install -r requirements.txt
```

### به‌روزرسانی pip
اگر با خطای نصب روبه‌رو شدی، pip را به‌روز کن. استفاده از pip جدیدتر معمولاً خطاهای وابستگی را کمتر می‌کند. [web:74][web:76]

```bash
pip install --upgrade pip
```

---

## ⚙️ تنظیمات WordPress

### مسیرهای مهم
WooCommerce و WordPress بر این اصل تکیه دارند که تغییرات سفارشی در `wp-content` انجام شود، نه در فایل‌های core. همچنین برای تغییرات طراحی و عملکرد بهتر است از Child Theme و افزونه سفارشی استفاده شود، نه ویرایش مستقیم فایل‌های اصلی. [web:60][web:73]

- `wp-content/plugins/` برای افزونه‌ها.
- `wp-content/themes/` برای قالب‌ها.
- `wp-config.php` برای تنظیمات محیط و امنیت.

### پیشنهادهای پایه
- WordPress و WooCommerce را به نسخه پایدار و به‌روز نگه دار.
- SSL/HTTPS را فعال کن.
- از Child Theme استفاده کن.
- بکاپ خودکار فعال باشد.
- تغییرات را ابتدا روی staging تست کن.

---

## 🧩 استفاده از ایجنت‌ها

### content-agent
برای تولید محتوای SEO محصولات:
```text
@content-agent: لطفاً محتوای کامل SEO شده برای این محصول تولید کن.
```

### image-agent
برای پردازش تصاویر:
```text
@image-agent: برای این SKU خروجی تصویر اصلی، گالری و thumbnail را آماده کن.
```

### ux-testing-agent
برای تست تجربه کاربری:
```text
@ux-testing-agent: این سناریوی خرید را بررسی کن و نقاط اصطکاک را بگو.
```

---

## 🧪 اولین تست

### تست پردازش تصویر
```bash
mkdir input_images
python off_image_editor.py
```

### نتیجه مورد انتظار
- حذف پس‌زمینه
- خروجی 1200×1200
- WebP + JPG
- حجم کنترل‌شده
- گزارش در پوشه `reports`

---

## 🛠 حل مشکلات

### خطا: rembg نصب نمی‌شود
```bash
pip install --upgrade pip
pip install rembg[cpu]
```

### خطا: Permission Denied در Mac/Linux
```bash
chmod +x scripts/*.py
```

### سایت کند است
- تصاویر را بهینه کن.
- کش را فعال کن.
- حجم گالری را کاهش بده.
- تنظیمات Performance را بررسی کن.

### تصاویر نمایش داده نمی‌شوند
- حجم فایل‌ها را چک کن.
- upload limit وردپرس را بررسی کن.
- مسیر فایل‌ها را دوباره کنترل کن.

---

## ✅ بهترین شیوه‌ها

- از `venv` برای Python استفاده کن.
- وابستگی‌ها را با `requirements.txt` مدیریت کن.
- فایل‌های WordPress core را دستکاری نکن.
- تغییرات را اول روی staging تست کن.
- تصاویر را قبل از آپلود بهینه کن.
- برای هر تغییر، rollback plan داشته باش.
- مستندات را به‌روز نگه دار.

---

## 📌 نتیجه

اگر این مراحل را درست انجام بدهی، بسته AI Off Collection آماده استفاده خواهد بود و می‌توانی با آن محتوا، تصویر، UX و فرآیندهای فروشگاه را مدیریت کنی.

---