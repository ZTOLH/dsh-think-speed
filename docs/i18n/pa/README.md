[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH واسطے Reasoning تے رفتار کنٹرول

DeepSeek Harness ماڈل چُنن والے وچ سِدھا ChatGPT طرز سوچ دی گہرائی تے رفتار دے کنٹرول۔ Microqian2th/dsh-codex-effort-slider (MIT) توں ڈھالیا گیا، اُس دا reasoning سلائیڈر تے DOM پل رکھ کے اصل درخواست بدلن والی رفتار تے Ultra گروہ بحث جوڑی گئی اے۔

## اہم خصوصیتاں

- Reasoning سلائیڈر سرکاری مینو دے reasoning.efforts تے defaultEffort نوں عکس دیندا اے؛ reasoning نہ ہووے تے کوئی انجکشن نئیں (fail-open)
- چار اصل رفتار دے درجے: Standard، Fast (اک effort ہیٹھاں + ٹول یاد دہانی)، Super Fast (سب توں گھٹ effort + ٹول صرف write/web_search/web_fetch تک)، Ultra (گروہ بحث)
- v1.10 توں Ultra گروہ بحث لازمی بناؤندی اے: Lead کردار ونڈدا اے → ممبر متوازی جواب دیندے نيں → موجودہ ماڈل سنتھیسس کردا اے؛ ممبر دیاں رائے سمیٹن یوگ reasoning وچ رہندیاں نيں
- بنیادی effort بتدریج چڑھن روکدا اے؛ ہتھوں سلائیڈر چھکنا رفتار Standard اُتے مڑ لیاؤندا اے؛ ناکام ممبر بدلے جاندے نيں تے کول ڈاؤن درج ہُندا اے، سرکاری سٹریم فال بیک نال

## جلدی شروعات

DSH پلگ اِن پینل توں `dsh-think-speed` انسٹال کرو یا `dsh plugin --profile desktop add dsh-think-speed` چلاؤ۔
reasoning والے ماڈل مینو کھولو: سلائیڈر تے رفتار لکیر دکھے گی؛ Ultra گنتی/درستگی سائیڈ بار More → Group Discussion وچ سٹ کرو۔
مفت inference لین واسطے ونڈوز اُتے مقامی Bun لوڑی اے (`~/.bun/bin/bun.exe`)، DSH مڑ چلاؤن دی لوڑ نئیں۔

## سسٹم دیاں لوڑاں

DeepSeek Harness ڈیسک ٹاپ تے reasoning efforts والا ماڈل؛ مفت ممبر لین واسطے اختیاری مقامی Bun۔

## نوٹس

- رفتار چُنن اُتے OpenAI service_tier نئیں بھیجیا جاندا (DSH اڈاپٹر وچ ایہو جیہا خانہ نئیں)؛ Super Fast ٹول محدود کردا اے، اس واسطے فائل پڑھن یا شیل کمانڈ واسطے مڑ بدلو۔
- Microqian2th/dsh-codex-effort-slider (MIT) توں ڈھالیا گیا۔

## لائسنس تے شکریہ

[MIT](../../../LICENSE); اپ سٹریم Microqian2th/dsh-codex-effort-slider MIT اے۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](../../../README.md)

