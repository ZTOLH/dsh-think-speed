[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-فکر سرعت - د DSH لپاره استدلال او سرعت کنټرولونه

د ChatGPT-سټایل فکر کولو ژور او سرعت کنټرولونه په مستقیم ډول د DeepSeek Harness ماډل پیکر کې ځای پرځای شوي. د Microqian2th / dsh-codex-effort-slider (MIT) څخه تطبیق شوی، د خپل استدلال سلائډر او DOM پل ساتلو سره چې د سرعت کچې اضافه کوي چې واقعیا غوښتنلیکونه بدلوي پشمول د الټرا ګروپ بحث.

## ځانګړتياوې

- د استدلال slider انعکاس رسمي مینو reasoning.efforts شمېر او defaultEffort؛ نه injection کله چې ماډل په دلیل (فایل-پرانستل)
- څلور ریښتیني سرعت کچې: معیاري، ګړندی (یو هڅه ټیټ + وسیله یادونه)، سوپر ګړندي (د لږترلږه هڅو + وسیلې محدود شوي چې لیکل / web_search / web _fetch) ، الټرا (د ډلې بحث)
- له v1.10 Ultra څخه د ډلې بحثونه پلي کوي: مشر رولونه ټاکي → غړي په موازي ډول ځواب ورکوي → اوسنی ماډل ترکیبوي؛ غړی نظرونه په تړلو استدلال کې پاتې کیږي
- د اساسي هڅه ratcheting مخنیوی کوي؛ لاسي slider drag سرعت ته معياري بیا تنظیموي؛ ناکام غړي بدل او cooldown-tracked، سره fallback رسمي جریان

## چټک پېل

د DSH پلگ ان پینل یا `dsh plugin --profile desktop add dsh-think-speed` څخه `dsh-think-speed` نصب کړئ.
د استدلال-توانا ماډل مینو خلاص کړئ چې د slider او سرعت قطار وګورئ؛ Ultra اندازه / دقیقیت لاندې سایډبار نور → ګروپ بحث تنظیم کړئ.
د وړيا استنباط لاري په Windows (`~/.bun/bin/bun.exe`) محلي Bun ته اړتيا لري، پرته له DSH بیا پیل.

## اړتياوې

DeepSeek Harness ډیسټاپ او د ماډل ملاتړ استدلال هڅې؛ محلي Bun اختیاري لپاره وړيا غړي lane.

## يادښتونه

- د سرعت انتخاب OpenAI service_tier نه لیږي (د DSH اډاپټر داسې ساحه نلري)؛ سوپر فټ وسایل محدودوي، نو د فایل لوست یا شیل امرونو لپاره بیرته بدل کړئ.
- له Microqian2th / dsh-codex-effort-slider (MIT) څخه تطبیق شوی.

## منښتليک او شکريه

[MIT] (LICENSE)؛ د سرپناه Microqian2th / dsh-codex-جهاد-slider دی MIT.

---

د نورو معلوماتو لپاره، screenshots او بشپړ اسناد، وګورئ [بشپړ ساده چينايي README](../../../README.md)

