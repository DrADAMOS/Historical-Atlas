# أطلس التاريخ والحروب — مشروع Android Studio

مشروع أندرويد جاهز يعتمد على Kotlin وAndroidX WebViewAssetLoader لتشغيل الأطلس التفاعلي بأداء أصلي مع دعم كامل للغة العربية (RTL)، وزر الرجوع، ومزامنة الوضع الليلي.

## خطوات التشغيل في Android Studio

1. فك ضغط هذا المجلد في جهازك.
2. افتح **Android Studio** واختر **File -> Open**.
3. حدد مجلد `HistoricalAtlasAndroid` واضغط **OK**.
4. انتظر اكتمال **Gradle Sync** (يتطلب اتصالاً بالإنترنت في المرة الأولى لتحميل مكتبات AndroidX وGradle 8.9).
5. اختر المحاكي أو هاتفك المتصل عبر USB ثم اضغط **Run (Shift+F10)**.

## بناء ملف APK للتثبيت المباشر

- من القائمة العلوية اختر **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
- بعد اكتمال البناء ستجد الملف في: `app/build/outputs/apk/debug/app-debug.apk`.
