لعبة هاله أونلاين — إعدادات Firebase مضافة

تم إدخال إعدادات Web App التي أرسلها المستخدم لمشروع hala-5bf40.
المتبقي قبل التشغيل:
1) من Firebase Console افتح Realtime Database وأنشئ قاعدة بيانات.
2) انسخ رابط قاعدة البيانات كما يظهر أعلى صفحة Realtime Database.
3) افتح firebase-config.js واستبدل ADD_REALTIME_DATABASE_URL_HERE بالرابط الحقيقي، مثال توضيحي فقط: https://اسم-المشروع-default-rtdb.firebaseio.com
4) من Authentication > Sign-in method فعّل Anonymous.
5) من Realtime Database > Rules الصق محتوى database.rules.json ثم اضغط Publish.
6) انشر جميع الملفات على GitHub Pages أو استضافة HTTPS.
7) أضف ملف الأغنية المسموح لك باستخدامه باسم music.mp3 بجانب index.html. يجب أن تضغط هاله زر تشغيل الأغنية على جهازها أيضًا.

تنبيه: لا تشارك ملف إعدادات Firebase في مجموعات عامة إذا كان يحتوي أي بيانات خاصة إضافية. قيمة apiKey الخاصة بتطبيق الويب ليست كلمة مرور؛ حماية البيانات تعتمد على Authentication وقواعد قاعدة البيانات.

تحديث: عدد الأسئلة مفتوح بلا حد أو عداد. عند كتابة السؤال «هو ينفع أقولك حاجة؟» وإرسال هاله لإجابتها، تنتقل اللعبة تلقائيًا إلى رسالة الحب على الجهازين.


مهم: لا يمكن تشغيل ملفات Firebase مباشرة من مدير الملفات (file://). انشرها على GitHub Pages أو استضافة HTTPS. لم يتم اختبار الاتصال الفعلي بقاعدة Firebase من داخل هذه الحزمة.


IMPORTANT - Realtime Database Rules
Open Firebase Console > Realtime Database > Rules, replace the rules with the contents of database.rules.json, then click Publish. The equality operators in this rules file use Firebase Rules syntax (==). Make sure Anonymous is enabled under Authentication > Sign-in method.
