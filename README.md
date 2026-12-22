# تطبيقاتي (MyApps)

تطبيق أندرويد يعرض تطبيقاتك اللي على `wavify.cyou`، تقارن النسخة المثبتة عندك بالنسخة الجديدة، وتضغط «تثبيت» أو «تحديث» فينزّل الـ APK ويفتح مثبّت النظام.

## المميزات
- قائمة التطبيقات من `https://wavify.cyou/apps.json` (اسم، أيقونة، رابط APK، نسخة، حجم، وصف).
- مقارنة النسخة المثبتة بـ PackageManager، وعرض «تحديث» لما يكون فيه أحدث.
- تنزيل بتقدم، وفتح مثبّت النظام تلقائيًا.
- تاب «المثبتة»: كل تطبيقات الجهاز بالنسخة ورقم البيلد، مع بحث.
- عربي RTL داكن، أنيميشن دخول للكاردات وتأثيرات ضغط، وخلفية متدرجة.
- أندرويد 8+ (minSdk 26)، من غير أي مكتبات خارجية.

## البناء
```bash
bash build.sh
```
محتاج Android SDK (build-tools 34، platform android-33) وJDK 17.

## صيغة apps.json
```json
{
  "apps": [
    {
      "id": "wavify",
      "name": "Wavify",
      "package": "com.wavify.app",
      "version": "14.8.12",
      "size": "36 MB",
      "desc": "مشغل موسيقى داكن وسريع",
      "icon": "https://wavify.cyou/icon.png",
      "apk": "https://wavify.cyou/dl/Wavify-Player.apk"
    }
  ]
}
```
