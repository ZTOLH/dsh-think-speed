[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · **मराठी** · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH साठी Reasoning व वेग नियंत्रण

DeepSeek Harness मॉडल निवडकर्त्यात थेट ChatGPT-शैली विचारखोली व वेग नियंत्रण. Microqian2th/dsh-codex-effort-slider (MIT) मधून रूपांतरित, त्याचा reasoning स्लाइडर व DOM ब्रिज ठेवून वास्तवात विनंती बदलणारा वेग व Ultra गटचर्चा जोडली आहे.

## मुख्य वैशिष्ट्ये

- Reasoning स्लाइडर अधिकृत मेन्यूतील reasoning.efforts व defaultEffort दर्पणासारखा दाखवतो; reasoning नसल्यास इंजेक्शन नाही (fail-open)
- चार खरे वेग स्तर: Standard, Fast (एक effort खाली + टूल स्मरण), Super Fast (कनिष्ठ effort + टूल्स write/web_search/web_fetch पुरते मर्यादित), Ultra (गटचर्चा)
- v1.10 पासून Ultra गटचर्चा अनिवार्य करते: Lead भूमिका वाटतो → सदस्य समांतर उत्तर देतात → सध्याचा मॉडल एकत्र करतो; सदस्य मते संकुचित reasoning मध्ये राहतात
- बेसलाइन effort क्रमिक वाढ रोखते; स्लाइडर हाताने ओढल्यास वेग Standard वर जातो; अपयशी सदस्य बदलले जातात व कूलडाउन नोंदला जातो, अधिकृत स्ट्रीम फॉलबॅकसह

## झटपट सुरुवात

DSH प्लगिन पॅनलमधून `dsh-think-speed` इन्स्टॉल करा किंवा `dsh plugin --profile desktop add dsh-think-speed` चालवा.
reasoning-सक्षम मॉडल मेन्यू उघडा: स्लाइडर व वेग ओळ दिसेल; Ultra संख्या/अचूकता साइडबार More → Group Discussion मध्ये ठरवा.
मोफत inference लेनसाठी Windows वर स्थानिक Bun लागतो (`~/.bun/bin/bun.exe`), DSH रीस्टार्टची गरज नाही.

## सिस्टम आवश्यकता

DeepSeek Harness डेस्कटॉप व reasoning efforts असलेले मॉडेल; मोफत सदस्य लेनसाठी ऐच्छिक स्थानिक Bun.

## टिपा

- वेग निवड OpenAI service_tier पाठवत नाही (DSH अडॉप्टरमध्ये असा फील्ड नाही); Super Fast टूल्स मर्यादित करते, त्यामुळे फाइल वाचन किंवा शेल कमांडसाठी परत बदला.
- Microqian2th/dsh-codex-effort-slider (MIT) मधून रूपांतरित.

## परवाना व श्रेय

[MIT](LICENSE); अपस्ट्रीम Microqian2th/dsh-codex-effort-slider MIT.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](README.md)

