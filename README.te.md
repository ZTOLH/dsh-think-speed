[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · **తెలుగు** · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH కోసం Reasoning & వేగ నియంత్రణ

DeepSeek Harness మోడల్ ఎంపికలోనే ChatGPT-శైలి ఆలోచన లోతు, వేగ నియంత్రణలు. Microqian2th/dsh-codex-effort-slider (MIT) నుండి స్వీకరించి దాని reasoning స్లైడర్, DOM బ్రిడ్జ్ నిలుపుకుని, అభ్యర్థనను నిజంగా మార్చే వేగ స్థాయిలు, Ultra గ్రూప్ చర్చ జోడించారు.

## ముఖ్య లక్షణాలు

- Reasoning స్లైడర్ అధికారిక మెనూలోని reasoning.efforts సంఖ్య, defaultEffort ను ప్రతిబింబిస్తుంది; reasoning లేని మోడల్‍లో ఇంజెక్షన్ లేదు (fail-open)
- నాలుగు నిజమైన వేగ స్థాయిలు: Standard, Fast (ఒక effort తక్కువ + టూల్ రిమైండర్లు), Super Fast (అత్యల్ప effort + టూల్లు write/web_search/web_fetch కు పరిమితం), Ultra (గ్రూప్ చర్చ)
- v1.10 నుండి Ultra గ్రూప్ చర్చను తప్పనిసరి చేస్తుంది: Lead పాత్రలు పంచుతాడు → సభ్యులు సమాంతరంగా సమాధానమిస్తారు → ప్రస్తుత మోడల్ సంశ్లేషణ చేస్తుంది; సభ్యుల దృశ్యాలు కుంచించదగిన reasoning లో ఉంటాయి
- బేస్‍లైన్ effort క్రమంగా పెరగకుండా చూస్తుంది; స్లైడర్ మాన్యువల్‍గా లాగితే వేగం Standard కు తిరిగి వస్తుంది; విఫల సభ్యులు మార్చబడి కూల్‍డౌన్ గుర్తించబడుతుంది, అధికారిక స్ట్రీమ్ ఫాల్‍బ్యాక్‍తో

## త్వరిత ప్రారంభం

DSH ప్లగిన్ ప్యానల్ నుండి `dsh-think-speed` ఇన్‍స్టాల్ చేయండి లేదా `dsh plugin --profile desktop add dsh-think-speed` నడపండి.
reasoning-సమర్థ మోడల్ మెనూ తెరవండి: స్లైడర్, వేగ వరుస కనిపిస్తాయి; Ultra సంఖ్య/ఖచ్చితత్వం సైడ్‍బార్ More → Group Discussion లో సెట్ చేయండి.
ఉచిత ఇన్‍ఫరెన్స్ లేన్‍కు Windows లో స్థానిక Bun అవసరం (`~/.bun/bin/bun.exe`), DSH రీస్టార్ట్ అవసరం లేదు.

## సిస్టమ్ అవసరాలు

DeepSeek Harness డెస్క్‍టాప్, reasoning efforts మద్దతిచ్చే మోడల్; ఉచిత సభ్య లేన్‍కు ఐచ్ఛిక స్థానిక Bun.

## గమనికలు

- వేగ ఎంపిక OpenAI service_tier పంపదు (DSH అడాప్టర్‍లో ఆ ఫీల్డ్ లేదు); Super Fast టూల్లను పరిమితం చేస్తుంది, కాబట్టి ఫైల్ చదవడం లేదా షెల్ కమాండ్లకు తిరిగి మార్చండి.
- Microqian2th/dsh-codex-effort-slider (MIT) నుండి స్వీకరించబడింది.

## లైసెన్స్ & కృతజ్ఞతలు

[MIT](LICENSE); అప్‍స్ట్రీమ్ Microqian2th/dsh-codex-effort-slider MIT.

---

పూర్తి వివరాలు, స్క్రీన్‌షాట్లు మరియు సాంకేతిక గమనికల కోసం చూడండి [పూర్తి చైనీస్ డాక్యుమెంటేషన్](README.md)

