زاد القارئ - تعليمات بناء APK من الهاتف فقط

ارفع محتويات هذا المجلد (وليس المجلد نفسه) إلى جذر مستودع GitHub:
- app/
- .github/
- build.gradle
- settings.gradle
- gradle.properties

بعد الرفع إلى الفرع main، يعمل GitHub Actions تلقائياً ويبني APK.

إذا لم يظهر مجلد .github عند فك الضغط أو رفع الملفات:
أنشئ في GitHub ملفاً جديداً بالمسار:
.github/workflows/build-apk.yml
وانسخ إليه محتوى ملف build-apk.yml الموجود داخل مجلد .github/workflows في المشروع.

تنزيل APK:
Repository > Actions > افتح أحدث تشغيل ناجح > Artifacts > ZadAlQari-debug-apk.
نزّل ملف ZIP الناتج، فك ضغطه، ثم ثبّت app-debug.apk على هاتفك.
