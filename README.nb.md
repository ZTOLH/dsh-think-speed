[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · **Norsk bokmål** · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Styring av resonering og hastighet for DSH

ChatGPT-lignende styring av tankedybde og hastighet, innebygd direkte i DeepSeek Harness' modellvelger. Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT) med bevart resoneringsskyver og DOM-bro, pluss hastighetsnivåer som faktisk endrer forespørsler og Ultra-gruppediskusjon.

## Hovedfunksjoner

- Resoneringsskyveren speiler antall reasoning.efforts og defaultEffort fra den offisielle menyen; ingen injeksjon når modellen mangler resonering (fail-open)
- Fire reelle hastighetsnivåer: Standard, Fast (ett nivå lavere + verktøypåminnelser), Super Fast (laveste nivå + verktøy begrenset til write/web_search/web_fetch), Ultra (gruppediskusjon)
- Fra v1.10 håndhever Ultra gruppediskusjon: Lead fordeler roller → medlemmer svarer parallelt → gjeldende modell oppsummerer; medlemsvisninger blir i sammenleggbar resonering
- Basenivå forhindrer eskalering; manuell dragning nullstiller hastigheten til Standard; mislykkede medlemmer erstattes med cooldown-sporing og reserve til offisiell strøm

## Hurtigstart

Installer `dsh-think-speed` fra DSH-pluginpanelet eller `dsh plugin --profile desktop add dsh-think-speed`.
Åpne menyen for en modell med resoneringsstøtte for å se skyveren og hastighetsraden; still inn Ultra-størrelse/-presisjon i sidepanelet Mer → Gruppediskusjon.
Den gratis inferensbanen krever lokal Bun på Windows (`~/.bun/bin/bun.exe`), uten å starte DSH på nytt.

## Systemkrav

DeepSeek Harness Desktop og en modell som støtter resoneringsnivåer; lokal Bun valgfri for gratis medlemsbane.

## Merknader

- Hastighetsvalget sender ikke OpenAI service_tier (DSH-adapteren har ikke dette feltet); Super Fast begrenser verktøy, så bytt tilbake før fillesing eller shell-kommandoer.
- Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT).

## Lisens og kredittering

[MIT](LICENSE); oppstrøms Microqian2th/dsh-codex-effort-slider er MIT.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](README.md)

