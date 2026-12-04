# مستودع بناء تطبيق الإعدادات (SettingsApp) — ملف التثبيت IPA

هذا مستودع صغير مخصص لبناء ملف التثبيت النهائي `SettingsApp.ipa` سحابياً عبر GitHub Actions، بدون أي ملفات ثقيلة.

## المحتوى
- `settings_ios_app_ready.zip` — حزمة مشروع تطبيق الإعدادات الكامل.
- `.github/workflows/build_settings_ipa.yml` — سير العمل اللي يبني الملف ويرفعه كـ Artifact.

## خطوات الرفع والتشغيل

1. اعمل مستودع جديد على GitHub (يفضّل Private) باسم مثلاً `settings-ipa-build`.
2. من داخل مجلد `ipa_build_repo` نفّذ:

```bash
git remote add origin https://github.com/<اسم-حسابك>/settings-ipa-build.git
git push -u origin master
```

3. بعد الرفع، ادخل على تبويب **Actions** في المستودع.
4. اختر شغلة **Build SettingsApp IPA** واضغط **Run workflow**.
5. استنّى من دقيقة إلى 3 دقايق لحد ما تخلّص.
6. من صفحة الشغلة، انزل تحت لقسم **Artifacts** وحمّل **SettingsApp-IPA**.
7. فك الضغط، هيطلع لك ملف `SettingsApp.ipa`.

## التثبيت على الآيفون عبر 3uTools

الملف الناتج غير موقّع، فتقدر من داخل 3uTools تستخدم خاصية توقيع الـ IPA بحساب Apple ID بتاعك ثم تثبته على الجهاز.

## ملاحظات
- الملفات اللي بتتغير (زي `settings_ios_app_ready.zip`) لو حدّثتها، ارفعها من جديد بـ `git add . && git commit -m update && git push`.
