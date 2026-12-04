# مستودع بناء تطبيق الإعدادات (SettingsApp) — ملف التثبيت IPA

هذا مستودع صغير مخصص لبناء ملف التثبيت النهائي `SettingsApp.ipa` سحابياً، بدون أي ملفات ثقيلة.

## المحتوى
- `settings_ios_app_ready.zip` — حزمة مشروع تطبيق الإعدادات الكامل.
- `.github/workflows/build_settings_ipa.yml` — سير عمل GitHub Actions.
- `codemagic.yaml` — سير عمل Codemagic (بديل جاهز).

## ملاحظة مهمة
حساب GitHub مقفول حالياً بسبب مشكلة في الفواتير، وده بيمنع تشغيل أي بناء عبر GitHub Actions
(جيت هاب بيرجّع: "The job was not started because your account is locked due to a billing issue").
لازم تتحل المشكلة من: GitHub → Settings → Billing and plans.

## الطريقة الأولى: GitHub Actions (بعد حل مشكلة الفواتير)
1. تأكد إن مشكلة الفواتير اتحلّت.
2. ادخل على تبويب **Actions** → **Build SettingsApp IPA** → **Run workflow**.
3. نزّل الـ Artifact باسم **SettingsApp-IPA** وفك الضغط.

## الطريقة الثانية: Codemagic (مش متأثرة بمشكلة جيت هاب)
1. افتح codemagic.io وسجّل دخول بحساب GitHub.
2. أضف هذا المستودع كتطبيق جديد، وCodemagic هيكتشف ملف `codemagic.yaml` لوحده.
3. اضغط **Start new build** واختر شغلة **build-settings-ipa**.
4. بعد ما تخلّص، نزّل ملف `SettingsApp.ipa` من قسم الـ Artifacts.

## التثبيت على الآيفون عبر 3uTools
الملف الناتج غير موقّع، فتقدر من داخل 3uTools تستخدم خاصية توقيع الـ IPA بحساب Apple ID بتاعك ثم تثبته.
