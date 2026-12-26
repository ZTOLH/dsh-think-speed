[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · **لہندا پنجابی** · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); اپ سٹریم Microqian2th/dsh-codex-effort-slider MIT اے۔

---

مکمل تفصیل، سکرین شاٹ تے تکنیکی نوٹس واسطے ویکھو [مکمل چینی دستاویزات](README.md)

