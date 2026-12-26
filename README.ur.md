[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · **اردو** · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH کے لیے Reasoning اور رفتار کنٹرول

DeepSeek Harness ماڈل منتخب کرنے والے میں براہِ راست ChatGPT طرز کی سوچ کی گہرائی اور رفتار کے کنٹرول۔ Microqian2th/dsh-codex-effort-slider (MIT) سے ڈھالا گیا، جس کا reasoning سلائیڈر اور DOM برج برقرار رکھا گیا ہے، ساتھ ہی درخواست کو واقعی بدلنے والی رفتار اور Ultra گروپ بحث شامل کی گئی ہے۔

## اہم خصوصیات

- Reasoning سلائیڈر سرکاری مینو کے reasoning.efforts اور defaultEffort کی عکس بندی کرتا ہے؛ reasoning نہ ہونے پر کوئی انجکشن نہیں (fail-open)
- چار حقیقی رفتار کی سطحیں: Standard، Fast (ایک effort نیچے + ٹول یاد دہانی)، Super Fast (کم ترین effort + ٹولز write/web_search/web_fetch تک محدود)، Ultra (گروپ بحث)
- v1.10 سے Ultra گروپ بحث لازمی بناتا ہے: Lead کردار تقسیم کرتا ہے → اراکین متوازی جواب دیتے ہیں → موجودہ ماڈل خلاصہ کرتا ہے؛ اراکین کے مناظر قابلِ تہ کرنے والی reasoning میں رہتے ہیں
- بنیادی effort بتدریج اضافہ روکتا ہے؛ دستی سلائیڈر گھسیٹنے پر رفتار Standard پر لوٹتی ہے؛ ناکام رکن بدلا جاتا ہے اور cooldown درج ہوتا ہے، سرکاری اسٹریم فال بیک کے ساتھ

## فوری آغاز

DSH پلگ اِن پینل سے `dsh-think-speed` انسٹال کریں یا `dsh plugin --profile desktop add dsh-think-speed` چلائیں۔
reasoning والے ماڈل مینو کو کھولیں: سلائیڈر اور رفتار کی سطر نظر آئے گی؛ Ultra تعداد/درستگی سائیڈ بار More → Group Discussion میں مقرر کریں۔
مفت inference لین کے لیے ونڈوز میں مقامی Bun درکار ہے (`~/.bun/bin/bun.exe`)، DSH دوبارہ شروع کرنے کی ضرورت نہیں۔

## سسٹم کی ضروریات

DeepSeek Harness ڈیسک ٹاپ اور reasoning efforts والا ماڈل؛ مفت رکن لین کے لیے اختیاری مقامی Bun۔

## نوٹس

- رفتار کا انتخاب OpenAI service_tier نہیں بھیجتا (DSH اڈاپٹر میں ایسا میدان نہیں)؛ Super Fast ٹولز محدود کرتا ہے، اس لیے فائل پڑھنے یا شیل کمانڈ کے لیے واپس بدلیں۔
- Microqian2th/dsh-codex-effort-slider (MIT) سے ڈھالا گیا۔

## لائسنس اور سہرا

[MIT](LICENSE); اپ اسٹریم Microqian2th/dsh-codex-effort-slider MIT ہے۔

---

مکمل تفصیلات، اسکرین شاٹس اور تکنیکی معلومات کے لیے دیکھیں [مکمل چینی دستاویزات](README.md)

