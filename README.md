# پروژه اپ موبایل آفلاین پرسمان معارفی بیدی (Porsman Bidi)

- **نام نمایشی برنامه:** Porsman Bidi
- **شناسه برنامه (`appId`):** ir.ostadbidi.porsmanbidi
- **پلتفرم‌ها:** اندروید و iOS (با Capacitor)

## مراحل اجرا در ویندوز
1. فایل فشرده را از حالت زیپ خارج کنید.
2. فایل `setup.bat` را اجرا کنید تا پکیج‌ها نصب شوند، فایل محلی `www/tailwind.js` دریافت شود و پوشه `android` ساخته شود.
3. در ترمینال داخل پوشه پروژه دستور `npx cap open android` را بزنید و در Android Studio خروجی `APK` یا `AAB` بگیرید.

## اجرای iOS روی مک
پس از انتقال پروژه به سیستم مک:
1. `npm install`
2. `npx cap add ios`
3. `npx cap sync ios`
4. `npx cap open ios` (ساخت خروجی در Xcode)
