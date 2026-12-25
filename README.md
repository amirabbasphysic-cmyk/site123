# کافه نور (Kafé Noor) — Static Persian RTL Website

این پروژه به‌صورت کامل با **HTML، CSS و Vanilla JavaScript** خالص ساخته شده و **بدون نیاز به هیچ ابزار ساخت (Build)، npm یا فریم‌ورک** آماده آپلود مستقیم (Drag & Drop) روی **GitHub Pages** است.

## ساختار فایل‌ها

- `index.html` — صفحه اصلی + بخش تعاملی جزئیات کورتادو مخملی (برگرفته از طراحی Stitch)
- `products.html` — منوی کامل با فیلتر دسته‌بندی، جستجو، مرتب‌سازی و مودال سفارشی‌سازی
- `about.html` — داستان کافه نور، مراحل آماده‌سازی و گالری محصولات
- `contact.html` — فرم تماس و ارسال مستقیم سفارش به تلگرام + سوالات متداول
- `assets/css/style.css` — استایل کامل و متغیرهای رنگی Stitch (Warm Ivory, Cream, Dark Wood, Muted Gold, Olive)
- `assets/js/data.js` — تنظیمات کافه، آیدی تلگرام و داده‌های دوزبانه منو
- `assets/js/app.js` — مدیریت سبد سفارش (`localStorage`)، تغییر زبان `فا / EN`، مودال محصول و ارسال سفارش تلگرام
- `assets/images/` — تصاویر استودیویی محصولات

## تغییر آیدی تلگرام سفارش

فایل `assets/js/data.js` را باز کرده و مقدار `telegramUsername` را به آیدی تلگرام خودتان تغییر دهید:

```js
window.CAFE_CONFIG = {
  telegramUsername: "KafeNoorOrder",
  ...
};
```

## انتشار در GitHub Pages

فقط فایل‌های `index.html`, `products.html`, `about.html`, `contact.html` و پوشه `assets/` را در مخزن GitHub آپلود (Drag & Drop) کنید و از بخش **Settings → Pages** شاخه اصلی (`main`) را انتخاب نمایید.
