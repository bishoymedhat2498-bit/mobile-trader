# تطبيق حسابات الموبايلات - أندرويد

التطبيق نفس البرنامج اللي على الويب، متغلّف بـ Capacitor.
بياناتك بتتخزن جوه التطبيق على الموبايل ومبتتمسحش غير لو مسحت التطبيق أو بياناته.
خد نسخة احتياطية من تبويب "الحسابات" بشكل دوري.

## الطريقة 1: بناء APK من غير ما تثبت حاجة على الكمبيوتر (GitHub)
1. اعمل حساب مجاني على github.com وأنشئ Repository جديد.
2. ارفع كل محتويات الفولدر ده (بما فيهم فولدر .github).
3. افتح تبويب Actions، واختار "Build APK" وبعدها Run workflow.
4. استنى 5 إلى 10 دقايق، وبعدها افتح التشغيلة الناجحة ونزّل ملف mobile-trader-apk من Artifacts.
5. فك الضغط وانقل app-debug.apk للموبايل وثبّته (فعّل "التثبيت من مصادر غير معروفة").

## الطريقة 2: البناء على الكمبيوتر
المطلوب: Node.js 18+ و Android Studio.
npm install
npx cap add android
npx cap sync android
npx cap open android

في Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
الملف بيطلع في: android/app/build/outputs/apk/debug/app-debug.apk

## لتعديل البرنامج بعد كده
عدّل ملف www/index.html وبعدها:
npx cap sync android
وابني الـ APK تاني.

## للنشر على Google Play
محتاج بناء نسخة release موقّعة (AAB) وحساب مطوّر على Google Play.
الـ APK ده (debug) مناسب للاستخدام الشخصي والمشاركة المباشرة.
