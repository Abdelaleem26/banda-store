# Banda | باندا — متجر أزياء

موقع متجر ملابس أونلاين (**نموذج تجريبي للعرض**): المنتجات والأسعار وكميات المخزون أمثلة محفوظة في متصفح الزائر، ومفيش طلبات أو مدفوعات حقيقية بتتنفذ.

An Arabic RTL clothing-store demo: catalog, filters, cart and a demo checkout, mobile-first. Products, prices and stock counts are samples stored in the browser.

**الموقع المباشر:** https://abdelaleem26.github.io/banda-store/

## المميزات
- كتالوج بتصنيفات وفلاتر (بحث، سعر، مقاس، لون، المتاح فقط) وترتيب
- صفحة منتج سريعة باختيار اللون والمقاس، وكميات مخزون تجريبية لكل مقاس ولون
- سلة شراء وإتمام طلب تجريبي باختيار منطقة الشحن وطريقة الدفع عند الاستلام
- تتبع طلب تجريبي برقم الطلب ورقم الموبايل
- حفظ السلة والمخزون التجريبي والطلبات في `localStorage`، مع زرار لإعادة ضبط بيانات العرض
- واجهة عربية RTL متجاوبة مع الجوال

## التقنيات
HTML وCSS وJavaScript (Alpine.js من CDN) — من غير أي أدوات بناء. بيانات المنتجات في `assets/data.js` ومنطق المتجر في `assets/app.js`.

## التشغيل
افتح `index.html` في المتصفح مباشرة (محتاج إنترنت لتحميل Alpine.js والخطوط من CDN)، أو شغّل أي خادم ملفات بسيط:

```bash
python3 -m http.server 8000
```

وبعدين افتح http://localhost:8000

قبل الاستخدام الحقيقي: اربط المتجر بقاعدة بيانات ومخزون فعلي وبوابة دفع، واستبدل المنتجات والأسعار ورقم التواصل ببيانات حقيقية.

---

إعداد: عبدالعليم جمال — Junior Full-Stack Developer، المنصورة، مصر.
GitHub: https://github.com/Abdelaleem26

## صور من الموقع

| الرئيسية | الأقسام | وصل حديثًا |
|---|---|---|
| ![الرئيسية](screenshots/1-home.png) | ![الأقسام](screenshots/2-categories.png) | ![وصل حديثًا](screenshots/3-new-arrivals.png) |

| الكتالوج | الجوال | كتالوج الجوال |
|---|---|---|
| ![الكتالوج](screenshots/4-catalog.png) | ![الجوال](screenshots/5-mobile.png) | ![كتالوج الجوال](screenshots/6-mobile-catalog.png) |
