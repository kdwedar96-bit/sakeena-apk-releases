# إصدارات تطبيق سَكينة لأندرويد
هذا المستودع يضم نسخ APK العامة وبيان التحديث لتطبيق سَكينة.
## أحدث إصدار
**1.1.1 — build 14**، معرّف التطبيق `com.khaled.sakeena`.
- [صفحة الإصدار وملاحظاته](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/tag/v1.1.1-build14)
- [تنزيل APK](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/download/v1.1.1-build14/sakeena-1.1.1-build14-release.apk)
- [بصمة SHA-256](https://github.com/kdwedar96-bit/sakeena-apk-releases/releases/download/v1.1.1-build14/SHA256SUMS.txt)
- بيان التحديث: `https://raw.githubusercontent.com/kdwedar96-bit/sakeena-apk-releases/main/latest.json`
## التحديثات والإشعارات
يتحقق التطبيق من بيان الإصدار عند فتحه. عند توفر إصدار أحدث، يعرض معلوماته ويفتح رابط التنزيل بعد اختيار المستخدم؛ لا ينزّل التطبيق APK ولا يثبّته تلقائيًا. إشعارات الدفع عبر Firebase Cloud Messaging (FCM) غير مفعّلة.
## التحقق
تحقّقنا من الحزمة بعد الرفع: SHA-256 مطابق للملف المبني، والمانيفست يقول `versionCode` 14 و`versionName` 1.1.1، والملف موقّع بنفس شهادة الإصدار السابق. التثبيت على الجهاز يدوي؛ التطبيق لا ينزّل التحديثات ولا يثبّتها تلقائيًا.
