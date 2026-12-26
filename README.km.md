[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · **ភាសាខ្មែរ** · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — គ្រប់គ្រងការគិត និងល្បឿនសម្រាប់ DSH

ការគ្រប់គ្រងជម្រៅនៃការគិត និងល្បឿនទម្រង់ ChatGPT ដែលបានបង្កប់ដោយផ្ទាល់ក្នុងឧបករណ៍ជ្រើសម៉ូដែល DeepSeek Harness។ កែសម្រួលពី Microqian2th/dsh-codex-effort-slider (MIT) ដោយរក្សាប៊ូតុងរុញការគិត និងស្ពាន DOM ព្រមទាំងបន្ថែមកម្រិតល្បឿនដែលផ្លាស់ប្ដូរសំណើពិតប្រាកដ និងការពិភាក្សាជាក្រុម Ultra។

## មុខងារសំខាន់ៗ

- ប៊ូតុងរុញការគិតឆ្លុះបញ្ចាំងចំនួន reasoning.efforts និង defaultEffort ពីម៉ឺនុយផ្លូវការ; មិនបញ្ចូលអ្វីទេបើម៉ូដែលគ្មានការគិត (fail-open)
- កម្រិតល្បឿនពិតប្រាកដ ៤ មុខ: Standard, Fast (ទាបជាងមួយកម្រិត + ការរំលឹកឧបករណ៍), Super Fast (កម្រិតទាបបំផុត + ឧបករណ៍ដាក់កំណត់តែ write/web_search/web_fetch), Ultra (ពិភាក្សាជាក្រុម)
- តាំងពី v1.10 Ultra អនុវត្តការពិភាក្សាជាក្រុម៖ Lead ចែកតួនាទី → សមាជិកឆ្លើយក្នុងពេលជាមួយគ្នា → ម៉ូដែលបច្ចុប្បន្នសង្ខេប; ទិដ្ឋភាពសមាជិកនៅក្នុងផ្នែកគិតដែលអាចបត់បាន
- កម្រិតមូលដ្ឋានការពារកុំឱ្យកម្រិតកើនឡើងជាប់ៗគ្នា; ការអូសដោយដៃកំណត់ល្បឿនត្រឡប់ទៅ Standard; សមាជិកបរាជ័យត្រូវជំនួសដោយតាមដាន cooldown និងមានជម្រើសបម្រុងទៅ stream ផ្លូវការ

## ចាប់ផ្តើមរហ័ស

ដំឡើង `dsh-think-speed` ពីបន្ទះ plugin របស់ DSH ឬ `dsh plugin --profile desktop add dsh-think-speed`។
បើកម៉ឺនុយម៉ូដែលដែលគាំទ្រការគិត ដើម្បីឃើញប៊ូតុងរុញ និងជួរល្បឿន; កំណត់ទំហំ/ភាពត្រឹមត្រូវរបស់ Ultra នៅផ្ទាំងចំហៀង More → Group Discussion។
ផ្លូវ inference ឥតគិតថ្លៃ ត្រូវការ Bun ក្នុងម៉ាស៊ីនលើ Windows (`~/.bun/bin/bun.exe`) ដោយមិនចាំបាច់ចាប់ផ្ដើម DSH ឡើងវិញ។

## តម្រូវការប្រព័ន្ធ

DeepSeek Harness Desktop និងម៉ូដែលដែលគាំទ្រកម្រិតគិត; Bun ក្នុងម៉ាស៊ីនជាជម្រើសសម្រាប់ផ្លូវសមាជិកឥតគិតថ្លៃ។

## កំណត់ចំណាំ

- ការជ្រើសល្បឿនមិនបញ្ជូន OpenAI service_tier ទេ (អាដាប់ទ័រ DSH គ្មានវាលនេះ)។ Super Fast ដាក់កំណត់ឧបករណ៍ ដូច្នេះត្រឡប់មកវិញពេលអានឯកសារ ឬបញ្ជា shell។
- កែសម្រួលពី Microqian2th/dsh-codex-effort-slider (MIT)។

## អាជ្ញាប័ណ្ណ និងការទទួលស្គាល់

[MIT](LICENSE)។ upstream Microqian2th/dsh-codex-effort-slider ជា MIT។

---

សម្រាប់ព័ត៌មានលម្អិត រូបភាពអេក្រង់ និងកំណត់ចំណាំបច្ចេកទេស សូមមើល [ឯកសារភាសាចិនពេញលេញ](README.md)

