# بناء ملف APK لبرنامج Etaar-D عبر GitHub Actions

## هيكل الملفات داخل المستودع (Repository):
```
├── .github/
│   └── workflows/
│       └── build-apk.yml
├── www/
│   └── index.html   <-- ضع ملف HTML الخاص ببرنامج Etaar-D هنا
├── package.json
└── capacitor.config.json
```

## خطوات التشغيل:
1. فك الضغط عن هذا الملف، وضع ملف `index.html` الخاص بك داخل مجلد `www`.
2. ارفع جميع الملفات والمجلدات (بما فيها مجلد `.github`) إلى مستودعك على **GitHub**.
3. ادخل على تبويب **Actions** في GitHub، وستجد عملية البناء (**Build Etaar-D Android APK**) تعمل تلقائياً.
4. بعد انتهاء البناء (حوالي دقيقتين)، اضغط على العملية المكتملة وانزل للأسفل عند **Artifacts** لتحميل ملف `Etaar-D-APK`.
