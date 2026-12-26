[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); अपस्ट्रीम Microqian2th/dsh-codex-effort-slider MIT.

---

संपूर्ण तपशील, स्क्रीनशॉट आणि तांत्रिक माहितीसाठी पहा [संपूर्ण चीनी दस्तऐवज](../../../README.md)

