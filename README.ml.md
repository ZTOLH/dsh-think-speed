[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · **മലയാളം** · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH-യ്ക്കുള്ള ചിന്താ, വേഗ നിയന്ത്രണം

DeepSeek Harness-ന്റെ മോഡൽ തിരഞ്ഞെടുപ്പിൽ നേരിട്ട് ഉൾച്ചേർത്ത ChatGPT ശൈലിയിലുള്ള ചിന്താ ആഴ, വേഗ നിയന്ത്രണം. Microqian2th/dsh-codex-effort-slider (MIT)-ൽ നിന്ന് സ്വീകരിച്ച് ചിന്താ സ്ലൈഡറും DOM പാലവും നിലനിർത്തി, അഭ്യർത്ഥനങ്ങൾ യഥാർത്ഥത്തിൽ മാറ്റുന്ന വേഗ നിലകളും Ultra ഗ്രൂപ്പ് ചർച്ചയും ചേർത്തിരിക്കുന്നു.

## പ്രധാന സവിശേഷതകൾ

- ചിന്താ സ്ലൈഡർ ഔദ്യോഗിക മെനുവിലെ reasoning.efforts എണ്ണവും defaultEffort-ഉം പ്രതിഫലിപ്പിക്കുന്നു; മോഡലിൽ ചിന്ത ഇല്ലെങ്കിൽ ഒന്നും കുത്തിവയ്ക്കുന്നില്ല (fail-open)
- നാല് യഥാർത്ഥ വേഗ നിലകൾ: Standard, Fast (ഒരു നില താഴെ + ടൂൾ ഓർമ്മപ്പെടുത്തലുകൾ), Super Fast (ഏറ്റവും താഴെ + write/web_search/web_fetch-ൽ മാത്രം ടൂളുകൾ), Ultra (ഗ്രൂപ്പ് ചർച്ച)
- v1.10 മുതൽ Ultra ഗ്രൂപ്പ് ചർച്ച നിർബന്ധമാക്കുന്നു: Lead റോളുകൾ വീതിക്കുന്നു → അംഗങ്ങൾ സമാന്തരമായി ഉത്തരം നൽകുന്നു → നിലവിലെ മോഡൽ സംഗ്രഹിക്കുന്നു; അംഗ ദൃശ്യങ്ങൾ മടക്കാവുന്ന ചിന്തയിൽ തുടരുന്നു
- അടിസ്ഥാന നില ക്രമേണ വർദ്ധന തടയുന്നു; മാനുവൽ വലിക്കൽ വേഗം Standard-ലേക്ക് മടക്കുന്നു; പരാജയപ്പെട്ട അംഗങ്ങളെ മാറ്റി cooldown രേഖപ്പെടുത്തുകയും ഔദ്യോഗിക സ്ട്രീമിലേക്ക് മടങ്ങുകയും ചെയ്യുന്നു

## വേഗത്തിലുള്ള തുടക്കം

DSH പ്ലഗ്ഇൻ പാനലിൽ നിന്ന് `dsh-think-speed` ഇൻസ്റ്റാൾ ചെയ്യുക അല്ലെങ്കിൽ `dsh plugin --profile desktop add dsh-think-speed` പ്രവർത്തിപ്പിക്കുക.
ചിന്താ പിന്തുണയുള്ള മോഡൽ മെനു തുറന്ന് സ്ലൈഡറും വേഗ വരിയും കാണുക; Ultra വലുപ്പം/കൃത്യത സൈഡ് ബാർ More → Group Discussion-ൽ ക്രമീകരിക്കുക.
സൗജന്യ ഇൻഫറൻസ് പാതയ്ക്ക് Windows-ൽ പ്രാദേശിക Bun (`~/.bun/bin/bun.exe`) ആവശ്യമാണ്, DSH റീസ്റ്റാർട്ട് ചെയ്യാതെ.

## സിസ്റ്റം ആവശ്യകതകൾ

DeepSeek Harness Desktop, ചിന്താ ശ്രമം പിന്തുണയ്ക്കുന്ന മോഡൽ; സൗജന്യ അംഗ പാതയ്ക്ക് പ്രാദേശിക Bun ഓപ്ഷണൽ.

## കുറിപ്പുകൾ

- വേഗ തിരഞ്ഞെടുപ്പ് OpenAI service_tier അയയ്ക്കുന്നില്ല (DSH അഡാപ്റ്ററിൽ ആ ഫീൽഡ് ഇല്ല); Super Fast ടൂളുകൾ പരിമിതപ്പെടുത്തുന്നതിനാൽ ഫയൽ വായനയ്ക്കോ ഷെൽ കമാൻഡുകൾക്കോ തിരിച്ച് മാറുക.
- Microqian2th/dsh-codex-effort-slider (MIT)-ൽ നിന്ന് സ്വീകരിച്ചത്.

## ലൈസൻസും അംഗീകാരവും

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT ആണ്.

---

പൂർണ്ണ വിവരങ്ങൾ, സ്ക്രീൻഷോട്ടുകൾ, സാങ്കേതിക കുറിപ്പുകൾ എന്നിവയ്ക്കായി കാണുക [പൂർണ്ണ ചൈനീസ് ഡോക്യുമെന്റേഷൻ](README.md)

