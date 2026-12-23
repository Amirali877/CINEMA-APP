# CINEMA APP
نسخه اولیه وب‌اپلیکیشن موبایلی CINEMA با Supabase.

## راه‌اندازی
1. در `js/config.js` مقدار `SUPABASE_PUBLISHABLE_KEY` را با کلید Publishable پروژه خود جایگزین کنید.
2. پروژه را روی GitHub قرار دهید.
3. در تنظیمات Supabase > Authentication > URL Configuration، آدرس سایت منتشرشده را به Site URL و Redirect URLs اضافه کنید.
4. برای پیش‌نمایش، فایل را با یک وب‌سرور محلی اجرا کنید؛ باز کردن مستقیم `index.html` ممکن است به‌دلیل ES Modules کار نکند.

## ساخت APK
این پروژه نسخه وب است. برای APK باید Capacitor نصب و پیکربندی شود:
- `npm install`
- `npm install @capacitor/core @capacitor/cli @capacitor/android`
- `npx cap init CINEMA com.example.cinema --web-dir=.` 
- `npx cap add android`
ساخت APK نهایی با Android SDK/Gradle در GitHub Actions یا محیط سازگار انجام می‌شود.

## محدودیت‌های این نسخه
- آپلود و پخش کیفیت اصلی پیاده‌سازی شده است.
- گزینه‌های کیفیت پایین‌تر فعلاً غیرفعال‌اند؛ برای تبدیل واقعی ویدئو به 144p/240p/360p/480p/720p به سرویس پردازش ویدئو در سرور نیاز است. این نسخه نباید وانمود کند فایل را تبدیل کرده است.
- آپلود مستقیم به Supabase Storage به سقف حجم و محدودیت‌های پلن وابسته است. برای فایل‌های بزرگ باید resumable upload و فضای ذخیره‌سازی مناسب اضافه شود.
- این نسخه پایه است و پیش از استفاده عمومی باید سیاست‌های امنیتی و محدودیت‌های انتشار تکمیل و تست شوند.
