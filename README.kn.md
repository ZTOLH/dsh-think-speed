[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · **ಕನ್ನಡ** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH ಗಾಗಿ Reasoning ಮತ್ತು ವೇಗ ನಿಯಂತ್ರಣ

DeepSeek Harness ಮಾದರಿ ಆಯ್ಕೆಯಲ್ಲೇ ನೇರವಾಗಿ ChatGPT-ಶೈಲಿ ಚಿಂತನಾ ಆಳ ಮತ್ತು ವೇಗ ನಿಯಂತ್ರಣ. Microqian2th/dsh-codex-effort-slider (MIT) ನಿಂದ ಅಳವಡಿಸಿಕೊಳ್ಳಲಾಗಿದೆ, ಅದರ reasoning ಸ್ಲೈಡರ್ ಮತ್ತು DOM ಸೇತುವೆ ಉಳಿಸಿಕೊಂಡು ವಿನಂತಿಯನ್ನು ನಿಜವಾಗಿ ಬದಲಾಯಿಸುವ ವೇಗ ಮತ್ತು Ultra ಗುಂಪು ಚರ್ಚೆ ಸೇರಿಸಲಾಗಿದೆ.

## ಪ್ರಮುಖ ವೈಶಿಷ್ಟ್ಯಗಳು

- Reasoning ಸ್ಲೈಡರ್ ಅಧಿಕೃತ ಮೆನುವಿನ reasoning.efforts ಸಂಖ್ಯೆ ಮತ್ತು defaultEffort ಪ್ರತಿಬಿಂಬಿಸುತ್ತದೆ; reasoning ಇಲ್ಲದ ಮಾದರಿಯಲ್ಲಿ ಯಾವುದೇ ಸೇರ್ಪಡೆ ಇಲ್ಲ (fail-open)
- ನಾಲ್ಕು ನಿಜವಾದ ವೇಗ ಮಟ್ಟಗಳು: Standard, Fast (ಒಂದು effort ಕಡಿಮೆ + ಸಾಧನ ಜ್ಞಾಪನೆ), Super Fast (ಕನಿಷ್ಠ effort + ಸಾಧನಗಳು write/web_search/web_fetch ಗೆ ಸೀಮಿತ), Ultra (ಗುಂಪು ಚರ್ಚೆ)
- v1.10 ರಿಂದ Ultra ಗುಂಪು ಚರ್ಚೆಯನ್ನು ಕಡ್ಡಾಯಗೊಳಿಸುತ್ತದೆ: Lead ಪಾತ್ರಗಳನ್ನು ಹಂಚುತ್ತಾನೆ → ಸದಸ್ಯರು ಸಮಾನಾಂತರವಾಗಿ ಉತ್ತರಿಸುತ್ತಾರೆ → ಪ್ರಸ್ತುತ ಮಾದರಿ ಸಂಶ್ಲೇಷಿಸುತ್ತದೆ; ಸದಸ್ಯರ ಅಭಿಪ್ರಾಯಗಳು ಮಡಿಸಬಹುದಾದ reasoning ನಲ್ಲಿ ಉಳಿಯುತ್ತವೆ
- ಮೂಲ effort ಕ್ರಮೇಣ ಏರಿಕೆ ತಡೆಯುತ್ತದೆ; ಸ್ಲೈಡರ್ ಕೈಯಾರೆ ಎಳೆದರೆ ವೇಗ Standard ಗೆ ಮರಳುತ್ತದೆ; ವಿಫಲ ಸದಸ್ಯರನ್ನು ಬದಲಾಯಿಸಲಾಗುತ್ತದೆ ಮತ್ತು ತಂಪಾಗಿಸುವ ಸಮಯ ದಾಖಲಾಗುತ್ತದೆ, ಅಧಿಕೃತ ಸ್ಟ್ರೀಮ್ ಪರ್ಯಾಯ ಮಾರ್ಗದೊಂದಿಗೆ

## ತ್ವರಿತ ಪ್ರಾರಂಭ

DSH ಪ್ಲಗಿನ್ ಫಲಕದಿಂದ `dsh-think-speed` ಸ್ಥಾಪಿಸಿ ಅಥವಾ `dsh plugin --profile desktop add dsh-think-speed` ಚಲಾಯಿಸಿ.
reasoning-ಸಮರ್ಥ ಮಾದರಿ ಮೆನು ತೆರೆದು ಸ್ಲೈಡರ್ ಮತ್ತು ವೇಗ ಸಾಲು ನೋಡಿ; Ultra ಸಂಖ್ಯೆ/ನಿಖರತೆಯನ್ನು ಪಕ್ಕಪಟ್ಟಿ More → Group Discussion ನಲ್ಲಿ ಹೊಂದಿಸಿ.
ಉಚಿತ inference ಹಾದಿಗೆ Windows ನಲ್ಲಿ ಸ್ಥಳೀಯ Bun ಅಗತ್ಯ (`~/.bun/bin/bun.exe`), DSH ಮರುಪ್ರಾರಂಭ ಅಗತ್ಯವಿಲ್ಲ.

## ಸಿಸ್ಟಮ್ ಅವಶ್ಯಕತೆಗಳು

DeepSeek Harness ಡೆಸ್ಕ್‌ಟಾಪ್ ಮತ್ತು reasoning efforts ಬೆಂಬಲಿಸುವ ಮಾದರಿ; ಉಚಿತ ಸದಸ್ಯ ಹಾದಿಗೆ ಐಚ್ಛಿಕ ಸ್ಥಳೀಯ Bun.

## ಟಿಪ್ಪಣಿಗಳು

- ವೇಗ ಆಯ್ಕೆ OpenAI service_tier ಕಳುಹಿಸುವುದಿಲ್ಲ (DSH ಅಡಾಪ್ಟರ್‌ನಲ್ಲಿ ಆ ಕ್ಷೇತ್ರ ಇಲ್ಲ); Super Fast ಸಾಧನಗಳನ್ನು ಸೀಮಿತಗೊಳಿಸುತ್ತದೆ, ಆದ್ದರಿಂದ ಫೈಲ್ ಓದಲು ಅಥವಾ ಶೆಲ್ ಆಜ್ಞೆಗಳಿಗೆ ಹಿಂದೆ ಬದಲಾಯಿಸಿ.
- Microqian2th/dsh-codex-effort-slider (MIT) ನಿಂದ ಅಳವಡಿಸಿಕೊಳ್ಳಲಾಗಿದೆ.

## ಪರವಾನಗಿ ಮತ್ತು ಕೃತಜ್ಞತೆ

[MIT](LICENSE); ಮೂಲ Microqian2th/dsh-codex-effort-slider MIT.

---

ಸಂಪೂರ್ಣ ವಿವರ, ಸ್ಕ್ರೀನ್‌ಶಾಟ್ ಮತ್ತು ತಾಂತ್ರಿಕ ಟಿಪ್ಪಣಿಗಳಿಗಾಗಿ ನೋಡಿ [ಸಂಪೂರ್ಣ ಚೀನೀ ದಸ್ತಾವೇಜು](README.md)

