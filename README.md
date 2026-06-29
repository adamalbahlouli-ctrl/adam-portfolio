# Adam El Bahlouli — Portfolio Website

> Personal portfolio and demo showcase built with pure HTML, CSS & JavaScript.

---

## 📁 Project Directory Structure

```
adam-portfolio/
│
├── index.html              ← الصفحة الرئيسية (Main Portfolio Page)
│                              • Hero section with photo
│                              • Demo showcase cards (links to demo pages)
│                              • Why Work With Me section
│                              • Work Process steps
│                              • Contact form & social links
│                              • Mobile-responsive navigation
│
├── restaurant.html         ← ديمو مطعم (Restaurant Demo)
│                              • Hero with full-screen background
│                              • About / Our Story section
│                              • Interactive tabbed Menu (Starters, Mains, Desserts, Drinks)
│                              • Experience & Gallery sections
│                              • Table reservation form
│                              • Mobile-responsive navigation ✅
│
├── clinic.html             ← ديمو عيادة طبية (Medical Clinic Demo)
│                              • Hero with doctor image & trust badges
│                              • Medical services grid
│                              • Doctor profiles section
│                              • Stats bar
│                              • How It Works process steps
│                              • Patient testimonials
│                              • Appointment booking form
│                              • Multi-column footer
│                              • Mobile-responsive navigation ✅
│
├── portfolio.html          ← ديمو بورتفوليو مستقل (Freelancer Portfolio Demo)
│                              • Custom cursor animation
│                              • Services grid (hover effects)
│                              • Work / Projects showcase
│                              • About section with skills pills
│                              • Client testimonials
│                              • Pricing packages
│                              • Contact form
│                              • Mobile-responsive navigation ✅
│
├── adam.html               ← redirect page → يعيد التوجيه لـ index.html
│
├── site.zip                ← نسخة مضغوطة من المشروع
│
└── README.md               ← هذا الملف / هيكل المشروع
```

---

## 🐛 Bugs Fixed

| # | File | Bug | Fix Applied |
|---|------|-----|-------------|
| 1 | `adam.html` | `</adam skama>` — وسم إغلاق خاطئ بدلاً من `</title>` | ✅ إصلاح الوسم وإعادة بناء الصفحة |
| 2 | `adam.html` | رابط لملف `main.css` غير موجود | ✅ إزالة الرابط المكسور |
| 3 | `adam.html` | `>` إضافية في نهاية الملف `</html>>` | ✅ تم الحذف |
| 4 | `adam.html` | صفحة فارغة بالكامل | ✅ تحويلها لصفحة redirect |
| 5 | `index.html` | روابط الديمو تبدأ بـ `/` مما يكسرها في البيئة المحلية | ✅ `href="/restaurant.html"` → `href="restaurant.html"` |
| 6 | `index.html` | `var(--gray-700)` غير معرف في `:root` | ✅ إضافة `--gray-700: #3F3F4A` |
| 7 | `index.html` | غياب `meta description` | ✅ إضافة meta description و author |
| 8 | `portfolio.html` | زر الهامبرغر بدون `onclick` ولا وظيفة `toggleMenu()` | ✅ إضافة id + onclick + function |
| 9 | `portfolio.html` | لا يوجد `mobile-menu` div | ✅ إضافة القائمة المتنقلة الكاملة |
| 10 | `portfolio.html` | غياب `meta description` | ✅ إضافة meta description و author |
| 11 | `restaurant.html` | زر الهامبرغر بدون `onclick` ولا وظيفة `toggleMenu()` | ✅ إضافة id + onclick + function |
| 12 | `restaurant.html` | لا يوجد `mobile-menu` div | ✅ إضافة القائمة المتنقلة الكاملة |
| 13 | `restaurant.html` | غياب `meta description` | ✅ إضافة meta description و author |
| 14 | `clinic.html` | زر الهامبرغر بدون `onclick` ولا وظيفة `toggleMenu()` | ✅ إضافة id + onclick + function |
| 15 | `clinic.html` | لا يوجد `mobile-menu` div | ✅ إضافة القائمة المتنقلة الكاملة |
| 16 | `clinic.html` | `footer-bottom` موجود خارج وسم `<footer>` | ✅ تصحيح الترتيب البنائي |
| 17 | `clinic.html` | غياب `meta description` | ✅ إضافة meta description و author |

---

## ✅ Features Added to Demo Pages

كل صفحة ديمو (`restaurant`, `clinic`, `portfolio`) تحتوي الآن على:
- **زر "← Back to Adam.dev"** في شريط التنقل — يُعيد الزائر للصفحة الرئيسية
- **قائمة متنقلة كاملة** تفتح/تغلق عند الضغط على أيقونة الهامبرغر
- **إغلاق تلقائي للقائمة** عند الضغط خارجها
- **meta description** لتحسين محركات البحث (SEO)

---

## 🎨 Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Vanilla CSS with CSS custom properties (variables)
- **JavaScript** — Vanilla JS (no frameworks or libraries)
- **Google Fonts** — Inter, Syne, Playfair Display, DM Serif Display
- **Unsplash** — Placeholder images via CDN

---

## 🚀 How to Run

فتح المشروع محلياً:
```bash
# الطريقة الأبسط — افتح index.html مباشرة في المتصفح
# أو استخدم Live Server في VS Code
```

> **ملاحظة**: الروابط بين الصفحات تعمل بشكل صحيح بالمسارات النسبية.  
> لا حاجة لأي سيرفر أو بيئة تشغيل.

---

*Built with care — Adam El Bahlouli © 2025*
