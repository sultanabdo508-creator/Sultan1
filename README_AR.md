# رفيق المذاكرة – مشروع Android

هذا مشروع Android Studio مبدئي لتغليف تطبيق متابعة المذاكرة داخل WebView.

## المتطلبات
- Android Studio حديث.
- JDK 17.
- اتصال إنترنت أول مرة لتنزيل Gradle و Android Gradle Plugin.
- هاتف Android 13 للاختبار.

## بناء APK
1. فك ضغط الملف.
2. افتح مجلد `RafiqStudyAndroid` من Android Studio عبر **Open**.
3. انتظر اكتمال Gradle Sync.
4. اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. بعد نجاح البناء اختر **locate** لفتح مجلد `app/build/outputs/apk/debug/`.
6. انقل `app-debug.apk` إلى الهاتف وثبّته. قد تحتاج السماح بالتثبيت من هذا المصدر.

## ملاحظات
- `targetSdk` مضبوط على 33 (Android 13)، والحد الأدنى Android 6.
- بيانات HTML تُحفظ في تخزين WebView المحلي على الجهاز.
- هذه حزمة مصدر وليست APK جاهزاً. يجب بناؤها باستخدام Android Studio.
- المؤقت الحالي يعمل داخل التطبيق؛ لا يُضمن استمرار تحديثه بعد إغلاق التطبيق أو إيقافه في الخلفية.
