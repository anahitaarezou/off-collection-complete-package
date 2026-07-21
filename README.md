# 🚀 Off Collection - Complete AI Assistant Package

[![Version](https://img.shields.io/badge/version-2.0-blue.svg)](#)
[![License](https://img.shields.io/badge/license-Private-red.svg)](#)
[![Platform](https://img.shields.io/badge/platform-WordPress%20%7C%20WooCommerce-brightgreen.svg)](#)

بسته جامع دستیار هوش مصنوعی برای طراحی، توسعه و مدیریت فروشگاه آنلاین Off Collection.

---

## 📋 درباره پروژه

**Off Collection** یک فروشگاه آنلاین لباس با رویکرد **Affordable Luxury** است که از سال 2016 به‌صورت حضوری در قزوین فعالیت داشته و اکنون در حال راه‌اندازی فروشگاه دیجیتال خود است. این بسته برای راه‌اندازی، مدیریت و توسعه فروشگاه بر پایه WordPress + WooCommerce طراحی شده است. [web:60][web:78]

### مشخصات پروژه

| مشخصه | مقدار |
|---|---|
| نام برند | Off Collection |
| صنعت | Fashion & Apparel E-commerce |
| مدل کسب‌وکار | O2O (Offline-to-Online) |
| پلتفرم | WordPress + WooCommerce |
| هاستینگ | Mizbanfa (ایران) |
| بازار هدف | ایران (فارسی‌زبان) |
| موقعیت | قزوین، چهارراه شهرداری، بوتیک Off |
| وضعیت | Pre-Launch / MVP Phase |
| محصولات اولیه | 14 محصول |
| قیمت | 537,000 - 2,200,000 تومان |

---

## 📦 محتویات بسته

```text
off-collection-complete-package/
├── README.md
├── MAIN_PROMPT.md
├── SETUP_GUIDE.md
├── agents/
│   ├── content-agent.md
│   ├── image-agent.md
│   └── ux-testing-agent.md
├── scripts/
│   ├── off_image_editor.py
│   ├── off_workflow.py
│   └── requirements.txt
├── templates/
│   ├── product-database-template.xlsx
│   ├── shipping-zones-config.json
│   └── woocommerce-import-template.csv
├── checklists/
│   ├── pre-launch-checklist.md
│   ├── ux-testing-checklist.md
│   └── seo-checklist.md
└── docs/
    ├── taxonomy-structure.md
    ├── shipping-strategy.md
    ├── roadmap.md
    └── brand-guidelines.md
```

---

## 🎯 شروع سریع

### مرحله 1: راه‌اندازی ربات AI
- محتوای `MAIN_PROMPT.md` را در Custom Instructions یا Project Instructions قرار بده.
- برای ChatGPT از بخش Custom Instructions استفاده کن.
- برای Claude یک Project با نام Off Collection بساز و محتوای فایل را در Project Instructions قرار بده.

### مرحله 2: نصب ابزارهای Python

```bash
cd scripts
python -m venv venv
```

#### Windows
```cmd
venv\Scripts\activate
pip install -r requirements.txt
```

#### Mac / Linux
```bash
source venv/bin/activate
pip install -r requirements.txt
```

### مرحله 3: اولین تست

```bash
mkdir input_images
python off_image_editor.py
```

خروجی در `output_images/` ساخته می‌شود:
- `main/`
- `gallery/`
- `thumbnail/`
- `reports/`

---

## 🚀 استفاده در پروژه واقعی

### تولید محتوای محصول با AI
```text
من یک محصول دارم:
- SKU: OFF-W-SHO-001
- نام: شومیز لینن سفید زنانه
- قیمت: 950,000 تومان
- جنس: لینن 100%
- رنگ: سفید
- سایز: M, L
- فصل: تابستان

@content-agent: لطفاً محتوای کامل SEO شده تولید کن
```

### پردازش تصاویر محصولات
```bash
python off_image_editor.py
```

### تست کامل سایت قبل از راه‌اندازی
```text
لطفاً Pre-Launch Checklist را گام‌به‌گام با من طی کن
```

---

## 🗺 نقشه راه توسعه

### Phase 1: MVP
- سایت بدون خطا
- 14 محصول اولیه
- پرداخت فعال
- ارسال فعال

### Phase 2: Launch
- اولین فروش‌های واقعی
- Analytics فعال
- کمپین راه‌اندازی

### Phase 3: Growth
- بهینه‌سازی نرخ تبدیل
- کالکشن‌ها و کمپین‌ها
- ایمیل مارکتینگ

### Phase 4: Automation
- CRM
- باشگاه مشتریان
- اتوماسیون بازاریابی

### Phase 5: Scale
- PWA
- شخصی‌سازی
- سیستم وفاداری پیشرفته

### Phase 6: Brand
- اپلیکیشن موبایل
- Marketplace
- برند دیجیتال مستقل

مستندات کامل در: `docs/roadmap.md`

---

## 🛠 ابزارها و تکنولوژی

### پلتفرم اصلی
- CMS: WordPress (latest)
- E-commerce: WooCommerce (latest)
- Server: PHP 7.4+ | MySQL 5.7+
- Hosting: Mizbanfa (Iran)

### افزونه‌های فعال
- Performance: WP-Optimize
- Security: Wordfence + Really Simple Security
- Logistics: پست پیشتاز
- Payment: Bank Saman Gateway

### ابزارهای توسعه
- Python 3.8+
- Pillow
- rembg
- OpenCV
- ChatGPT / Claude

---

## 📚 مستندات

### راهنماهای اصلی
- `SETUP_GUIDE.md`
- `docs/taxonomy-structure.md`
- `docs/shipping-strategy.md`
- `docs/brand-guidelines.md`

### ایجنت‌های AI
- `agents/content-agent.md`
- `agents/image-agent.md`
- `agents/ux-testing-agent.md`

### چک‌لیست‌ها
- `checklists/pre-launch-checklist.md`
- `checklists/ux-testing-checklist.md`
- `checklists/seo-checklist.md`

---

## 🆘 حل مشکلات رایج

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

### تصاویر بارگذاری نمی‌شوند
- حجم فایل‌ها را چک کن.
- مطمئن شو تصاویر زیر 150KB هستند.
- upload limit وردپرس را بررسی کن.

---

## 📊 معیارهای موفقیت

### Phase 1 - اهداف 3 ماهه
- Page Speed (Mobile): بالای 85/100
- LCP: کمتر از 2.0s
- Conversion Rate: بالای 1.5%
- Cart Abandonment: کمتر از 70%
- Monthly Orders: 50+
- Customer Satisfaction: بالای 8/10
- Zero Critical Bugs

---

## 🤝 مشارکت و پشتیبانی

این پروژه به‌صورت خصوصی توسط تیم Off Collection نگهداری می‌شود.

- Instagram: [@off70qazvin](https://instagram.com/off70qazvin)
- Location: قزوین، چهارراه شهرداری، بوتیک Off
- AI Assistant: استفاده از `MAIN_PROMPT.md`

---

## 📝 یادداشت نسخه

### نسخه 2.0
- پرامپت کامل ربات AI
- 3 ایجنت تخصصی
- اسکریپت‌های Python
- چک‌لیست‌های قبل از لانچ
- Roadmap 6 فازی
- مستندات جامع

### نسخه 1.0
- پرامپت ساده
- بدون اتوماسیون

---

## 🎯 هدف نهایی

تبدیل Off Collection به یکی از بهترین فروشگاه‌های آنلاین لباس ایران با تمرکز بر کیفیت، قیمت مناسب، و تجربه کاربری استثنایی.

---

## 🌟 ویژگی‌های منحصر به فرد

- **Affordable Luxury:** کیفیت پرمیوم با قیمت قابل دسترس
- **AI-Powered:** تولید محتوا و تصمیم‌گیری با هوش مصنوعی
- **Mobile-First:** طراحی برای کاربران موبایل
- **Iran-Optimized:** هماهنگ با بازار و زیرساخت ایران
- **Data-Driven:** تصمیم‌گیری بر اساس داده
- **Secure & Fast:** امنیت و سرعت در اولویت
- **Brand Experience:** نه فقط فروشگاه، بلکه تجربه برند

---

## ✅ Checklist استفاده

- [ ] `MAIN_PROMPT.md` در AI تنظیم شده است.
- [ ] `requirements.txt` نصب شده است.
- [ ] یک تصویر تست پردازش شده است.
- [ ] `pre-launch-checklist.md` مرور شده است.
- [ ] `roadmap.md` مطالعه شده است.
- [ ] ربات AI برای شروع آماده است.

---

## 🚀 بعدی چیست؟

1. `SETUP_GUIDE.md` را باز کن.
2. مراحل نصب را دنبال کن.
3. اولین محصول را با AI پردازش کن.
4. چک‌لیست پیش‌لانچ را کامل کن.
5. Launch را شروع کن.

---

ساخته شده با ❤️ برای Off Collection  
**Version 2.0 | Last Updated: 2026**