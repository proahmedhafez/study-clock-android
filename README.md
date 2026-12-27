# Study Clock — نسخة الأندرويد (النسخة الأولى بـFlutter) · Study Clock — Android (first build, Flutter)

دي أول نسخة من تطبيق «الساعة»: تطبيق ساعة مكتب ومذاكرة، اتعمل في ٢ ديسمبر ٢٠٢٦ بـ Flutter (أندرويد وويندوز من كود واحد). الريبو ده محفوظ كأرشيف للمرجع.

التطبيق الحالي اللي بيتطور وبيتوزع بقى نسخة Electron لويندوز: **[proahmedhafez/study-clock-windows](https://github.com/proahmedhafez/study-clock-windows)** — ١٨ وش ساعة، بومودورو، أصوات تركيز، مواد، عدّاد امتحان.

The first build of الساعة (Saa Clock), a desk and focus clock, made on December 2, 2026 with Flutter for Android and Windows from one codebase. This repo is kept as an archive.

The current app is the Electron build in **[proahmedhafez/study-clock-windows](https://github.com/proahmedhafez/study-clock-windows)**.

## اللي جوه الريبو · What's here

- `1-project.zip` — المشروع كامل: `pubspec.yaml`، `lib/` (`main.dart`, `faces.dart`, `core.dart`, `sections.dart`, `desktop.dart`)، خطوط IBM Plex Sans Arabic في `assets/fonts`، اختبارات في `test/`، ومشروع ويندوز في `windows/`.
- `.github/workflows/windows.yml` — بناء ويندوز لـFlutter.

المشروع مضغوط في ملف واحد، ففكّه الأول:

```bash
unzip 1-project.zip -d saa
cd saa
flutter pub get
flutter run -d windows   # أو -d android
```

## ملاحظة · Note

الأصوات (assets/audio) مش موجودة في النسخة المضغوطة — الموجود الخطوط والكود والاختبارات.

جميع الحقوق محفوظة © أحمد عبد الحافظ · All rights reserved © Ahmed Abdelhafez
