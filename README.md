# حاسبة الخدمة الوظيفية: مشروع APK

التطبيق يعمل بدون إنترنت، وبياناته كلها داخل المجلد www.

## الطريقة أ: بناء APK على الإنترنت (بدون تثبيت أي برنامج)
1. أنشئ حساباً مجانياً في github.com ثم مستودعاً جديداً (New repository).
2. ارفع محتويات هذا المجلد كلها إلى المستودع (Add file ثم Upload files).
   تأكد أن المجلد المخفي ".github" مرفوع أيضاً.
3. افتح تبويب Actions ثم Build APK ثم Run workflow.
4. بعد 5 إلى 8 دقائق افتح التشغيل المكتمل ونزّل الملف من Artifacts:
   service-calculator-apk (يحتوي app-debug.apk).
5. انقل الملف إلى الموبايل وثبّته (اسمح بالتثبيت من مصدر غير معروف).

## الطريقة ب: البناء على جهازك
المتطلبات: Node.js 18 أو أحدث، و JDK 17، و Android Studio.
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
ثم من Android Studio: Build ثم Build APK(s).
أو من الطرفية: `cd android && ./gradlew assembleDebug`
الملف الناتج: android/app/build/outputs/apk/debug/app-debug.apk

## تعديلات شائعة
- اسم التطبيق ومعرّفه: capacitor.config.json (غيّر appId إلى معرّف خاص بك).
- شكل التطبيق: www/index.html.
- بعد أي تعديل: `npx cap sync android` ثم أعد البناء.
- للنشر على متجر Google Play تحتاج نسخة Release موقّعة (AAB) بمفتاح خاص بك.
