# نشر الموقع على GitHub Pages

## سبب مشكلة 404
الصورة تظهر أن GitHub Pages لا يجد الملف المطلوب. في أغلب الحالات السبب هو:
- غياب `index.html` في جذر المشروع.
- رفع الملف داخل مجلد فرعي دون تغيير إعداد Pages.
- اختلاف حالة الحروف في اسم الملف أو المسار.
- اختيار فرع أو مجلد خاطئ في إعداد GitHub Pages.

## البنية الصحيحة للرفع من الجذر
ضع الملفات في جذر الـrepository بهذه الأسماء بالحروف الصغيرة:

```text
index.html
anapath-prototype.html
anapath-prototype-mobile.html
assets/
  favicon.png
  apple-touch-icon.png
  anadiag-logo-web.png
```

`index.html` هو نسخة الموقع الرئيسية وresponsive على الهاتف والحاسوب. ملف `anapath-prototype-mobile.html` هو النسخة المخصصة للموبايل. الأيقونات والصور مضمّنة داخل HTML، لكن ملفات `assets` مرفقة أيضًا للرجوع إليها.

## خطوات GitHub
1. ارفع ملفات الـZIP إلى جذر الـrepository، وليس داخل مجلد `uploads`.
2. افتح **Settings → Pages → Build and deployment**.
3. اختر **Deploy from a branch**.
4. اختر الفرع **`main`** والمجلد **`(root)`**، ثم اضغط **Save**.
5. إذا كنت تستخدم مجلد `docs` بدلاً من الجذر، ضع `index.html` و`assets` داخل `docs` واختر **docs folder** في الإعدادات.
6. انتظر دقيقة إلى دقيقتين ثم افتح:
   `https://USERNAME.github.io/REPOSITORY/`
   استبدل `USERNAME` و`REPOSITORY` باسم حسابك واسم المستودع.

## إن استمرت 404
- تأكد أن `index.html` موجود فعلًا في الفرع `main`، وليس محليًا فقط.
- تأكد أن الاسم مكتوب `index.html` بحروف صغيرة تمامًا؛ GitHub Pages حساس لحالة الحروف.
- جرّب الرابط مع `/` في آخره.
- إذا استخدمت مجلد فرعي، اربط إعداد Pages بذلك المجلد أو انقل الملفات إلى الجذر.
- أرسل رابط الـrepository إذا بقيت المشكلة لمعرفة المسار Exact.

## ملاحظة
لا تحتاج إلى خادم أو قاعدة بيانات للتجربة. الموقع prototype ثابت وWhatsApp وGoogle Maps تُفتح عند الطلب.
