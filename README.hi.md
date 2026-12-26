[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · **हिन्दी** · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH के लिए Reasoning और गति नियंत्रण

DeepSeek Harness मॉडल चयनकर्ता में सीधे ChatGPT-शैली सोच-गहराई और गति नियंत्रण। Microqian2th/dsh-codex-effort-slider (MIT) से अनुकूलित, जिसकी reasoning स्लाइडर और DOM ब्रिज रखी गई है, साथ ही वास्तव में अनुरोध बदलने वाली गति और Ultra समूह चर्चा जोड़ी गई है।

## मुख्य विशेषताएँ

- Reasoning स्लाइडर आधिकारिक मेन्यू के reasoning.efforts और defaultEffort को दर्पण की तरह दिखाता है; reasoning न होने पर कोई इंजेक्शन नहीं (fail-open)
- चार वास्तविक गति स्तर: Standard, Fast (एक effort नीचे + टूल रिमाइंडर), Super Fast (न्यूनतम effort + टूल सीमित write/web_search/web_fetch), Ultra (समूह चर्चा)
- v1.10 से Ultra समूह चर्चा लागू करता है: Lead भूमिकाएँ बाँटता है → सदस्य समानांतर उत्तर देते हैं → वर्तमान मॉडल संश्लेषण करता है; सदस्य दृश्य संपटनीय reasoning में रहते हैं
- बेसलाइन effort रैचेटिंग रोकता है; मैन्युअल स्लाइडर खींचने पर गति Standard पर लौटती है; विफल सदस्य बदले जाते हैं और कूलडाउन ट्रैक होता है, साथ ही आधिकारिक स्ट्रीम फ़ॉलबैक

## त्वरित आरंभ

DSH प्लगिन पैनल से `dsh-think-speed` इंस्टॉल करें या `dsh plugin --profile desktop add dsh-think-speed` चलाएँ।
Reasoning-सक्षम मॉडल मेन्यू खोलें: स्लाइडर और गति पंक्ति दिखेगी; Ultra संख्या/सटीकता साइडबार More → Group Discussion में सैट करें।
फ़्री इन्फ़रेंस लेन के लिए Windows पर स्थानीय Bun चाहिए (`~/.bun/bin/bun.exe`), DSH रीस्टार्ट की आवश्यकता नहीं।

## सिस्टम आवश्यकताएँ

DeepSeek Harness डेस्कटॉप और reasoning efforts सहित मॉडल; फ़्री सदस्य लेन के लिए वैकल्पिक स्थानीय Bun।

## नोट्स

- गति चयन OpenAI service_tier नहीं भेजता (DSH एडाप्टर में ऐसा कोई फ़ील्ड नहीं); Super Fast टूल सीमित करता है, इसलिए फ़ाइल पढ़ने या शेल कमांड के लिए वापस बदलें।
- Microqian2th/dsh-codex-effort-slider (MIT) से अनुकूलित।

## लाइसेंस और श्रेय

[MIT](LICENSE); अपस्ट्रीम Microqian2th/dsh-codex-effort-slider MIT है।

---

पूर्ण विवरण, स्क्रीनशॉट और तकनीकी जानकारी के लिए देखें [पूर्ण चीनी दस्तावेज़](README.md)

