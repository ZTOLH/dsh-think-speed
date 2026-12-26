[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · **Dansk** · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Styring af ræsonnering og hastighed til DSH

ChatGPT-lignende styring af tanke dybde og hastighed, indlejret direkte i DeepSeek Harness' modelvælger. Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT) med bevaret ræsonneringsskyder og DOM-bro, plus hastighedsniveauer der reelt ændrer forespørgsler og Ultra-gruppediskussion.

## Hovedfunktioner

- Ræsonneringsskyderen spejler antallet af reasoning.efforts og defaultEffort fra den officielle menu; ingen indsprøjtning når modellen ikke ræsonnerer (fail-open)
- Fire reelle hastighedsniveauer: Standard, Fast (et niveau lavere + værktøjspåmindelser), Super Fast (laveste niveau + værktøjer begrænset til write/web_search/web_fetch), Ultra (gruppediskussion)
- Siden v1.10 håndhæver Ultra gruppediskussion: Lead fordeler roller → medlemmer svarer parallelt → aktuel model sammenfatter; medlemsvisninger forbliver i sammenfoldelig ræsonnering
- Basalniveau forhindrer eskalering; manuel trækning nulstiller hastigheden til Standard; fejlede medlemmer erstattes med cooldown-sporing og reserve til officiel strøm

## Hurtig start

Installér `dsh-think-speed` fra DSH-pluginpanelet eller `dsh plugin --profile desktop add dsh-think-speed`.
Åbn menuen for en model med ræsonneringsstøtte for at se skyderen og hastighedsrækken; indstil Ultra-størrelse/præcision i sidepanelet Mere → Gruppediskussion.
Den gratis inferensbane kræver lokal Bun på Windows (`~/.bun/bin/bun.exe`), uden at genstarte DSH.

## Systemkrav

DeepSeek Harness Desktop og en model der understøtter ræsonneringsniveauer; lokal Bun valgfri til gratis medlemsbane.

## Noter

- Hastighedsvalget sender ikke OpenAI service_tier (DSH-adapteren har ikke det felt); Super Fast begrænser værktøjer, så skift tilbage før fillæsning eller shell-kommandoer.
- Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT).

## Licens og kreditering

[MIT](LICENSE); opstrøms Microqian2th/dsh-codex-effort-slider er MIT.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](README.md)

