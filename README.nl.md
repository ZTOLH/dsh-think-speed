[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · **Nederlands** · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Denk- en snelheidsregeling voor DSH

ChatGPT-stijl regeling van denkdiepte en snelheid, direct ingebed in de modelkiezer van DeepSeek Harness. Aangepast van Microqian2th/dsh-codex-effort-slider (MIT), met behoud van de redeneerschuif en DOM-brug, plus snelheidsniveaus die werkelijk verzoeken wijzigen en Ultra-groepsdiscussie.

## Belangrijkste functies

- Redeneerschuif volgt het aantal reasoning.efforts en defaultEffort van het officiële menu; geen injectie wanneer het model geen redenering heeft (fail-open)
- Vier echte snelheidsniveaus: Standard, Fast (één inspanning lager + tool-herinneringen), Super Fast (laagste inspanning + tools beperkt tot write/web_search/web_fetch), Ultra (groepsdiscussie)
- Sinds v1.10 handhaaft Ultra groepsdiscussie: Lead wijst rollen toe → leden antwoorden parallel → huidige model sinthetiseert; ledweergaven blijven in samenvouwbare redenering
- Basisinspanning voorkomt ratcheting; handmatig slepen zet snelheid terug naar Standard; mislukte leden worden vervangen en cooldown bijgehouden, met terugval naar de officiële stream

## Snel aan de slag

Installeer `dsh-think-speed` via het DSH-pluginpaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Open het menu van een model met redeneerondersteuning om de schuif en snelheidsrij te zien; stel Ultra-grootte/precisie in via zijbalk Meer → Groepsdiscussie.
De gratis inferentielane vereist lokaal Bun op Windows (`~/.bun/bin/bun.exe`), zonder DSH te herstarten.

## Systeemvereisten

DeepSeek Harness Desktop en een model dat redeneerinspanning ondersteunt; lokaal Bun optioneel voor gratis ledenlane.

## Opmerkingen

- Snelheidskeuze verstuurt geen OpenAI service_tier (de DSH-adapter heeft dat veld niet); Super Fast beperkt tools, schakel dus terug voor bestandslezing of shell-opdrachten.
- Aangepast van Microqian2th/dsh-codex-effort-slider (MIT).

## Licentie & bronvermelding

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](README.md)

