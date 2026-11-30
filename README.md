# واجهة — متجر البورتفوليو

موقع ثابت (HTML/CSS/JS) بدون بناء ولا حزم. يشتغل من أي استضافة ملفات (GitHub Pages، Vercel، Netlify).

## الملفات

| الملف | وش فيه |
|---|---|
| `index.html` | هيكل الصفحة والنصوص الثابتة (الهيرو، «وش يجيك»، كيف نشتغل، نموذج الطلب). |
| `js/config.js` | **كل اللي تحتاج تغيّره عادةً**: اسم المتجر، رقم الواتساب والإيميل، الباقات والأسعار، العوالم (التصاميم)، الأعمال الأخرى، الأسئلة الشائعة. |
| `js/store.js` | الحركة والتفاعل: خلفية WebGL، التمرير الناعم (Lenis)، تثبيت العوالم (GSAP)، نموذج الطلب. |
| `css/store.css` | التنسيق كامل. الخطوط: Zain (عناوين) + IBM Plex Sans Arabic (نصوص) + JetBrains Mono (أرقام). |
| `assets/work/` | صور التصاميم والمواقع (JPG). |

## إضافة تصميم (عالم) جديد

1. حط صورتين في `assets/work/`: واحدة سطح مكتب 1600px عرض، وواحدة جوال 640px عرض (واختياريًا صورة جوال طويلة للتمرير داخل الشاشة).
2. انسخ أي عنصر داخل `worlds` في `js/config.js` وعدّل: `id`، `name`، `en`، الوصف، الوسوم، السعر، الألوان (`palette` أربعة ألوان للخلفية، `accent` لون الأزرار، `ink` لون النص فوق الأزرار)، ومسارات الصور.
3. خلاص. العالم يطلع في القسم المثبّت وفي شريط التنقل وفي خيارات نموذج الطلب تلقائيًا.

## وين توصل الطلبات؟

- **واتساب**: عند الإرسال يفتح `wa.me/<رقمك>` برسالة جاهزة فيها كل تفاصيل الطلب. الرقم في `config.js → contact.whatsapp`.
- **إيميل** (نسخة احتياطية): يُرسل عبر FormSubmit إلى `contact.email`. أول مرة يجيك إيميل تفعيل من FormSubmit، اضغط رابط التفعيل مرة وحدة وبعدها كل الطلبات توصل تلقائيًا.

## المعاينة محليًا

```bash
python3 -m http.server 4350 --directory /Users/abdulmalekalghamdi/Desktop/portfolio-store
```

ثم افتح `http://localhost:4350`.

## النشر على GitHub Pages

```bash
cd /Users/abdulmalekalghamdi/Desktop/portfolio-store && git init && git add -A && git commit -m "Portfolio store" && gh repo create n8ww/portfolio-store --public --source=. --push
```

ثم فعّل Pages من فرع `main` (المجلد الجذر) في إعدادات المستودع.
