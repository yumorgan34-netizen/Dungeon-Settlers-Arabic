<div dir="rtl" align="center">

# تعريب Dungeon Settlers — مستوطنو الزنزانة

تعريب عربي لِـ Dungeon Settlers (Steam): القوائم والحوارات والأسماء والتلميحات والوصوف بالعربية، مع خط عربي مضمّن واتجاه صحيح من اليمين إلى اليسار.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Dungeon-Settlers-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0.1**](https://github.com/yumorgan34-netizen/Dungeon-Settlers-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Dungeon-Settlers-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Dungeon-Settlers-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

لعبة بناء وإدارة واستكشاف زنازين: تقود بعثة إلى زنزانة تبتلع العالم، تجمع أعضاء فريقك، تبني المستوطنة، وتواجه وحوش الزنزانة. التعريب يغطّي **8,838 نصًا قابلًا للترجمة** من أصل 10,425 صفًا في جدول نصوص اللعبة، مع إبقاء الرموز التقنية ولغات اللعبة الأخرى كما هي.

| | |
|---|---|
| **اللعبة** | Dungeon Settlers |
| **المعرّف على Steam** | [2798330](https://store.steampowered.com/app/2798330) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0.1 — 2026-12-26 |
| **نسخة اللعبة المختبرة** | 0.4.42 |
| **حجم الحزمة** | 80 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات وإنشاء الحملة واختيار السيناريو والصعوبة.
- أسماء العناصر والأسلحة والدروع والمباني والوحدات والمهارات والنقوش وأوصافها.
- تلميحات اللعب والنصوص التوضيحية والحوارات والنصوص السردية.
- الخط العربي والاتجاه الصحيح ومحاذاة الفقرات من اليمين.

## قبل التثبيت

- نسخة أصلية من **Dungeon Settlers** من Steam (رقم اللعبة 2798330) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.

## التثبيت

1. نزّل الحزمة `Dungeon_Settlers_ar_v1.0.1.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `DungeonSettlersArabic.exe`.
3. تأكّد من مجلد اللعبة (المجلد الذي فيه `DungeonSettlers.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
4. اضغط **ثبّت التعريب**.
5. افتح اللعبة من Steam. التعريب يظهر مباشرة في خانة English، ولا حاجة لتغيير لغة اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
DungeonSettlersArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

> **أول تشغيل:** قد يستغرق من دقيقة إلى ثلاث دقائق لتجهيز ملفات توافق المحرك تلقائيًا، دون الحاجة إلى إنترنت. انتظر حتى تظهر شاشة اللعبة ولا تغلقها.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `DungeonSettlersArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
DungeonSettlersArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Dungeon_Settlers_ar_v1.0.1.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## التحذير من برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- التعريب يستبدل النصوص الأصلية بالعربية داخل ملفات اللعبة عبر حزمة نصوصها.
- النصوص المرسومة داخل الصور تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0.1 — 2026-12-26

- تضمين مكتبات Unity الأساسية داخل الحزمة، فأول تشغيل لم يعد يحتاج اتصالًا بالإنترنت.
- إصلاح بيانات النسخة الأصلية في الحزمة ليعمل التحديث والإزالة بشكل صحيح.
- التعريب نفسه: 8,838 نصًا، بخط عربي واتجاه صحيح.

### v1.0.0 — 2026-12-26

- الإصدار الأول: تعريب 8,838 نصًا قابلًا للترجمة (القوائم، الإعدادات، العناصر، المهارات، النقوش، التلميحات، النصوص السردية).
- خط عربي ديناميكي داخل اللعبة (IBM Plex Sans Arabic) مع تشكيل الحروف واتجاه من اليمين إلى اليسار ومحاذاة الفقرات.
- دعم وسوم التنسيق الملوّنة داخل النصوص العربية.
- لانشر قياسي: تثبيت وإزالة وتحقق تلقائي مع نسخة احتياطية.

## الاعتمادات والحقوق

- **اللعبة:** Dungeon Settlers — CanOpener — Steam 2798330.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **الخط:** IBM Plex Sans Arabic (SIL Open Font License 1.1) — رخصة الخط مضمّنة في الحزمة ومجلد اللعبة.
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع.

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for **Dungeon Settlers** (Steam appid 2798330). It covers 8,838 translatable strings: menus, settings, items, skills, inscriptions, tooltips and narrative text, with an embedded Arabic TMP font, shaping, RTL layout and right alignment.

**Install:** close the game, unzip `Dungeon_Settlers_ar_v1.0.1.zip`, run `DungeonSettlersArabic.exe`, press install, then start the game from Steam. The first launch may take 1–3 minutes while BepInEx generates the IL2CPP interop assemblies locally — no internet connection is required. The launcher keeps a backup and restores it on removal. Steam → Verify integrity of game files also works.

This repository distributes translation files only — no game assets. The game and its assets belong to their owners.
