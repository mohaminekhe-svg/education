# EDU TRACK

## التشغيل
1. `npm install`
2. أنشئ مشروع Firebase وفعّل Authentication (البريد وكلمة المرور) وCloud Firestore.
3. انسخ `.env.example` إلى `.env` واملأ القيم من إعدادات تطبيق الويب.
4. انشر القواعد: `firebase deploy --only firestore:rules` (الملف `firestore.rules`).
5. `npm run dev`

## هيكل البيانات
كل شيء تحت `teachers/{uid}/...` (students, groups, subjects, attendance, payments, ...).
الدفعات والحضور وسجل العمليات لا تُحذف من العميل بحكم القواعد.
