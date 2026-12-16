# إصدارات تطبيق سَكينة لأندرويد

هذا المستودع يضم نسخ APK العامة وبيان التحديث لتطبيق سَكينة.

## أحدث إصدار

**1.1.0 — build 8**، معرّف التطبيق `com.khaled.sakeena`.

- [صفحة الإصدار وملاحظاته](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/tag/v1.1.0-build8)
- [تنزيل APK](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/download/v1.1.0-build8/sakeena-release-1.1.0-build8.apk)
- [بصمة SHA-256](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/download/v1.1.0-build8/SHA256SUMS.txt)
- بيان التحديث: `https://raw.githubusercontent.com/kdwedar96-bit/sakeena-apk-releases/main/latest.json`

## التحديثات والإشعارات

يتحقق التطبيق من بيان الإصدار عند فتحه. عند توفر إصدار أحدث، يعرض معلوماته ويفتح رابط التنزيل بعد اختيار المستخدم؛ لا ينزّل التطبيق APK ولا يثبّته تلقائيًا. إشعارات الدفع عبر Firebase Cloud Messaging (FCM) غير مفعّلة بعد.

## ملاحظات التوافق والتحقق

يحافظ build 8 على معرّف التطبيق الإنتاجي `com.khaled.sakeena` وتوقيع build 7، ويمكن تثبيته كتحديث عليه. نسخ المراجعة الأقدم التي استخدمت المعرّف المؤقت `com.example.prayer_time_prototype` لا تُحدّث مباشرةً إلى هذا التطبيق ولا تنتقل بياناتها المحلية تلقائيًا.

تغييرات الودجت وواجهة القرآن اجتازت مراجعة ملفات وموارد QA، لكنهما لم تُفحصا بصريًا على جهاز Android.
