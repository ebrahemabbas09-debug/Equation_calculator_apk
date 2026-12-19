# حاسبة المعادلات - مشروع أندرويد

التطبيق عبارة عن WebView بيعرض الحاسبة من app/src/main/assets/index.html (بيشتغل بدون إنترنت).
الاسم: حاسبة المعادلات | الحزمة: com.equationcalc.app | الأيقونة: res/mipmap-* و drawable-nodpi

## بناء APK
1) أندرويد ستوديو: File > Open على هالمجلد، وبعدين Build > Build Bundle(s) / APK(s) > Build APK(s).
   الملف بيطلع بـ app/build/outputs/apk/debug/app-debug.apk
2) بدون كمبيوتر: ارفع محتويات المجلد على مستودع GitHub، وافتح تبويب Actions > Build APK > Run workflow،
   وبعد دقائق نزّل الملف equation-calculator-apk من قسم Artifacts.
