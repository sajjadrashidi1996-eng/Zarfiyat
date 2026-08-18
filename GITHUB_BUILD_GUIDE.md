# ساخت APK رایگان با GitHub Actions

## 1) ساخت Repository
در GitHub یک repository بسازید. برای استفاده رایگان از Actions بهتر است repository را Public قرار دهید.

## 2) آپلود پروژه
محتویات پوشه `ZarfiyatNative` را داخل repository آپلود کنید. مهم است که پوشه `.github/workflows` نیز آپلود شود.

اگر کل پوشه `ZarfiyatNative` را به عنوان یک پوشه داخل repository آپلود کنید، Workflow فعلی هم به‌درستی آن را پیدا می‌کند.

## 3) اجرای Build
در GitHub:
`Actions` → `Build Zarfiyat APK` → `Run workflow`

بعد از پایان موفق Build:
`Actions` → اجرای موفق → بخش `Artifacts` → `Zarfiyat-debug-apk`

فایل ZIP مربوط به Artifact را دانلود و Extract کنید؛ داخل آن `app-debug.apk` قرار دارد.

## Google Maps
اگر کلید Maps دارید، در:
`Settings → Secrets and variables → Actions`
یک Repository Secret با نام `MAPS_API_KEY` بسازید.
اگر نداشته باشید، Build همچنان انجام می‌شود؛ فقط نقشه واقعی بدون کلید نمایش داده نمی‌شود.

## Firebase
برای Authentication واقعی، فایل `google-services.json` پروژه Firebase خودتان را داخل `app/` قرار دهید و آن را commit نکنید مگر اینکه تنظیمات امنیتی پروژه‌تان را رعایت کرده باشید. در این MVP، Firebase Auth dependency و repository آماده هستند؛ اتصال کامل Firebase بعد از قرار دادن فایل پیکربندی انجام می‌شود.

## نکته
Workflow Debug برای گرفتن APK قابل نصب و تست است. Release فعلی unsigned است و برای انتشار در Google Play باید با keystore خودتان امضا شود.
