[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · **தமிழ்** · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH-க்கான Reasoning மற்றும் வேகக் கட்டுப்பாடுகள்

DeepSeek Harness மாதிரித் தேர்வியிலேயே உட்பொதிக்கப்பட்ட ChatGPT பாணி சிந்தனை ஆழம் மற்றும் வேகக் கட்டுப்பாடுகள். Microqian2th/dsh-codex-effort-slider (MIT)-லிருந்து மாற்றியமைக்கப்பட்டு, அதன் reasoning சாய்வுத்தண்டு மற்றும் DOM பாலம் பாதுகாக்கப்பட்டு, கோரிக்கையை உண்மையில் மாற்றும் வேக நிலைகளும் Ultra குழு விவாதமும் சேர்க்கப்பட்டுள்ளன.

## முக்கிய அம்சங்கள்

- Reasoning சாய்வுத்தண்டு அதிகாரப்பூர்வ பட்டியலின் reasoning.efforts எண்ணிக்கை, defaultEffort-ஐப் பிரதிபலிக்கிறது; reasoning இல்லாத மாதிரியில் ஊசி இல்லை (fail-open)
- நான்கு உண்மையான வேக நிலைகள்: Standard, Fast (ஒரு effort குறைவு + கருவி நினைவூட்டல்கள்), Super Fast (மிகக் குறைந்த effort + கருவிகள் write/web_search/web_fetch மட்டுமே), Ultra (குழு விவாதம்)
- v1.10 முதல் Ultra குழு விவாதத்தைக் கட்டாயப்படுத்துகிறது: Lead பாத்திரங்கள் பங்கிடுகிறார் → உறுப்பினர்கள் ஒரே நேரத்தில் பதிலளிக்கிறார்கள் → தற்போதைய மாதிரி ஒருங்கிணைக்கிறது; உறுப்பினர் கருத்துகள் சுருக்கக்கூடிய reasoning-இல் உள்ளன
- அடிப்படை effort படிப்படியான அதிகரிப்பைத் தடுக்கிறது; கைமுறையாக இழுப்பதால் வேகம் Standard-க்குத் திரும்பும்; தோல்வியடைந்த உறுப்பினர்கள் மாற்றப்பட்டு குளிரூட்டல் கண்காணிக்கப்படும், அதிகாரப்பூர்வ ஸ்ட்ரீம் மாற்று வழியுடன்

## விரைவுத் தொடக்கம்

DSH செருகு நிரல் பலகையிலிருந்து `dsh-think-speed` நிறுவவும் அல்லது `dsh plugin --profile desktop add dsh-think-speed` இயக்கவும்.
reasoning ஆதரிக்கும் மாதிரி பட்டியலைத் திறந்து சாய்வுத்தண்டு மற்றும் வேக வரிசையைக் காணவும்; Ultra அளவு/துல்லியத்தைப் பக்கப்பட்டி More → Group Discussion-இல் அமைக்கவும்.
இலவச inference பாதைக்கு Windows-இல் உள்ளூர் Bun தேவை (`~/.bun/bin/bun.exe`), DSH மறுதொடக்கம் தேவையில்லை.

## கணினி தேவைகள்

DeepSeek Harness டெஸ்க்டாப் மற்றும் reasoning efforts ஆதரிக்கும் மாதிரி; இலவச உறுப்பினர் பாதைக்கு விருப்ப உள்ளூர் Bun.

## குறிப்புகள்

- வேகத் தேர்வு OpenAI service_tier அனுப்பாது (DSH மாற்றி-இணைப்பில் அந்தப் புலம் இல்லை); Super Fast கருவிகளைக் கட்டுப்படுத்துவதால் கோப்பு வாசிப்பு அல்லது ஷெல் கட்டளைக்கு மீண்டும் மாறவும்.
- Microqian2th/dsh-codex-effort-slider (MIT)-லிருந்து மாற்றியமைக்கப்பட்டது.

## உரிமம் & நன்றி

[MIT](LICENSE); மேல்நிலை Microqian2th/dsh-codex-effort-slider MIT.

---

முழு விவரங்கள், திரைச் சித்திரங்கள் மற்றும் தொழில்நுட்ப குறிப்புகளுக்கு பார்க்கவும் [முழு சீன ஆவணம்](README.md)

