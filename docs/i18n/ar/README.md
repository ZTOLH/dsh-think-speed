[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); المصدر Microqian2th/dsh-codex-effort-slider MIT.

---

للتفاصيل الكاملة واللقطات والملاحظات التقنية، راجع [التوثيق الصيني الكامل](../../../README.md)

