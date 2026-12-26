[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · **नेपाली** · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH का लागि तर्क र गति नियन्त्रण

DeepSeek Harness को मोडेल छनोटमै निर्मित ChatGPT-शैली सोचाइ गहिराइ र गति नियन्त्रण। Microqian2th/dsh-codex-effort-slider (MIT) बाट अनुकूलित, तर्क स्लाइडर र DOM पुल कायम राख्दै अनुरोध वास्तवमा बदल्ने गति स्तर र Ultra समूह छलफल थपिएको छ।

## मुख्य विशेषताहरू

- तर्क स्लाइडरले आधिकारिक मेनुको reasoning.efforts संख्या र defaultEffort झल्काउँछ; मोडेलमा तर्क नभए इन्जेक्सन हुँदैन (fail-open)
- चार वास्तविक गति स्तर: Standard, Fast (एक स्तर तल + उपकरण रिमाइन्डर), Super Fast (सबैभन्दा तल + write/web_search/web_fetch मा मात्र उपकरण सीमित), Ultra (समूह छलफल)
- v1.10 देखि Ultra ले समूह छलफल लागू गर्छ: Lead ले भूमिका बाँड्छ → सदस्यहरू समानान्तर उत्तर दिन्छन् → हालको मोडेल सारांशित गर्छ; सदस्य दृश्य पतनयोग्य तर्कभित्र रहन्छ
- आधार स्तरले क्रमिक वृद्धि रोक्छ; म्यानुअल तान्नाले गति Standard मा फर्काउँछ; असफल सदस्य बदलिन्छन् र cooldown मा राखिन्छ, आधिकारिक स्ट्रिममा फलब्याकसहित

## छिटो सुरुवात

DSH प्लगइन प्यानलबाट `dsh-think-speed` इन्स्टल गर्नुहोस् वा `dsh plugin --profile desktop add dsh-think-speed` चलाउनुहोस्।
तर्क समर्थन गर्ने मोडेल मेनु खोली स्लाइडर र गति पङ्क्ति हेर्नुहोस्; Ultra आकार/सटीकता साइडबार More → Group Discussion मा मिलाउनुहोस्।
निःशुल्क इन्फरेन्स लेनका लागि Windows मा स्थानीय Bun (`~/.bun/bin/bun.exe`) चाहिन्छ, DSH पुनःसुरु नगरी।

## प्रणाली आवश्यकताहरू

DeepSeek Harness Desktop र तर्क प्रयास समर्थन गर्ने मोडेल; निःशुल्क सदस्य लेनका लागि स्थानीय Bun वैकल्पिक।

## नोटहरू

- गति छनोटले OpenAI service_tier पठाउँदैन (DSH एडाप्टरमा यो फिल्ड छैन); Super Fast ले उपकरण सीमित गर्छ, त्यसैले फाइल पढ्न वा shell आदेशका लागि फर्किनुहोस्।
- Microqian2th/dsh-codex-effort-slider (MIT) बाट अनुकूलित।

## इजाजतपत्र र श्रेय

[MIT](LICENSE); अपस्ट्रिम Microqian2th/dsh-codex-effort-slider MIT हो।

---

पूर्ण विवरण, स्क्रिनसट र प्राविधिक नोटहरूका लागि हेर्नुहोस् [पूर्ण चिनियाँ कागजात](README.md)

