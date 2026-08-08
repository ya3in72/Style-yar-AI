# استایل‌یار AI — نسخه 0.3

این نسخه برای Build آنلاین آماده شده است.

در Codemagic:
- Project type را Flutter انتخاب کنید.
- Project path را `.` بگذارید.
- Branch را همان branch اصلی مخزن بگذارید.
- Workflow از `codemagic.yaml` استفاده می‌کند.
- قبل از Build، پلتفرم Android را با `flutter create . --platforms=android` ایجاد می‌کند.
- خروجی نهایی: `build/app/outputs/flutter-apk/app-release.apk`

این نسخه هنوز موتور واقعی Virtual Try-On و API هوش مصنوعی را ندارد؛ این‌ها مرحله بعد هستند.
