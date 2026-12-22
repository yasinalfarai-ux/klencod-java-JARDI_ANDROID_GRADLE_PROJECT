مشروع جَرْدي Jardi الأصلي لنظام Android
========================================
هذا مشروع Android Gradle حقيقي وليس ملف PWA منفرداً.
يحتوي على وحدة app مع com.android.application.

طريقة فتحه في Klencod IDE:
1) فك ضغط الملف ZIP كاملاً.
2) من Klencod IDE اختر فتح مشروع Android / Open Project.
3) اختر المجلد الرئيسي JARDI_ANDROID_PROJECT الذي يحتوي settings.gradle و build.gradle.
4) اختر Release ثم Build.
5) اسم التطبيق في الجهاز: جردي Jardi.
6) أيقونة التطبيق وشاشة البداية تحمل شعار YASIN TECH المرفق.

ملاحظات:
- يتطلب البناء Android Gradle Plugin 8.7.3 وGradle 8.9 وJDK 17 أو توافقاً أحدث يوفره محرك البناء.
- يحتاج أول بناء إلى تنزيل Android Gradle Plugin وAndroid SDK إذا لم تكن متوفرة في بيئة البناء.
- تم تضمين واجهة جردي داخل assets لتعمل محلياً داخل WebView.
- استيراد Excel مهيأ لفتح منتقي ملفات Android.
- بعض مكتبات Excel الموجودة في واجهة الويب يتم تحميلها من CDN، لذلك قد تحتاج اتصالاً بالإنترنت أول مرة.
- رمز الدخول الافتراضي: 1234. يمكن تغييره إلى 4 أو 5 أرقام من إعدادات التطبيق.
