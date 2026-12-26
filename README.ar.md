[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · **مصرى** · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — التحكم في Reasoning والسرعة لـ DSH

أدوات تحكم بعمق التفكير والسرعة بأسلوب ChatGPT مدمجة مباشرة في منتقي نماذج DeepSeek Harness. مُكيَّفة من Microqian2th/dsh-codex-effort-slider (MIT) مع الحفاظ على منزلق reasoning وجسر DOM، وإضافة مستويات سرعة تغيّر الطلبات فعلياً ونقاش المجموعة Ultra.

## المميزات الرئيسية

- منزلق reasoning يعكس عدد reasoning.efforts وdefaultEffort في القائمة الرسمية؛ بلا حقن إذا لم يدعم النموذج reasoning (fail-open)
- أربعة مستويات سرعة حقيقية: Standard، Fast ( effort أقل بواحدة + تذكيرات الأدوات)، Super Fast (أدنى effort + الأدوات محصورة في write/web_search/web_fetch)، Ultra (نقاش جماعي)
- منذ v1.10 يفرض Ultra النقاش الجماعي: Lead يوزّع الأدوار → الأعضاء يجيبون بالتوازي → النموذج الحالي يركّب النتائج؛ وتظهر آراء الأعضاء في reasoning قابل للطي
-  effort الأساسي يمنع التصاعد التدريجي؛ سحب المنزلق يدوياً يعيد السرعة إلى Standard؛ الأعضاء الفاشلون يُستبدلون مع تتبع فترة التهدئة، مع تراجع إلى البث الرسمي

## البدء السريع

ثبّت `dsh-think-speed` من لوحة إضافات DSH أو نفّذ `dsh plugin --profile desktop add dsh-think-speed`.
افتح قائمة نموذج يدعم reasoning لترى المنزلق وصف السرعة؛ اضبط عدد/dقة Ultra من الشريط الجانبي More → Group Discussion.
مسار الاستدلال المجاني يحتاج Bun محلياً على ويندوز (`~/.bun/bin/bun.exe`) دون إعادة تشغيل DSH.

## متطلبات النظام

DeepSeek Harness سطح المكتب ونموذج يدعم reasoning efforts؛ Bun محلي اختياري لمسار الأعضاء المجاني.

## ملاحظات

- اختيار السرعة لا يرسل OpenAI service_tier (لا يوجد هذا الحقل في محول DSH)؛ Super Fast يقيد الأدوات، لذا عدّل عند قراءة الملفات أو أوامر الصدفة.
- مُكيَّف من Microqian2th/dsh-codex-effort-slider (MIT).

## الترخيص والحقوق

[MIT](LICENSE); المصدر Microqian2th/dsh-codex-effort-slider MIT.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](README.md)

