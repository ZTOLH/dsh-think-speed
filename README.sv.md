[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · **Svenska** · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Styrning av resonering och hastighet för DSH

ChatGPT-liknande styrning av tanke Djup och hastighet, inbäddad direkt i DeepSeek Harness modellväljare. Anpassad från Microqian2th/dsh-codex-effort-slider (MIT) med bevarat resoneringsreglage och DOM-brygga, plus hastighetsnivåer som faktiskt ändrar förfrågningar och Ultra-gruppdiskussion.

## Huvudfunktioner

- Resoneringsreglaget speglar antalet reasoning.efforts och defaultEffort från officiella menyn; ingen injektion när modellen saknar resonering (fail-open)
- Fyra riktiga hastighetsnivåer: Standard, Fast (en nivå lägre + verktygspåminnelser), Super Fast (lägsta nivå + verktyg begränsade till write/web_search/web_fetch), Ultra (gruppdiskussion)
- Sedan v1.10 genomdriver Ultra gruppdiskussion: Lead fördelar roller → medlemmar svarar parallellt → aktuell modell sammanfattar; medlemsvyer ligger kvar i sammanfällbar resonering
- Basnivå förhindrar eskalering; manuell dragning återställer hastigheten till Standard; misslyckade medlemmar ersätts med cooldown-spårning och reserv till officiell ström

## Snabbstart

Installera `dsh-think-speed` från DSH-pluginpanelen eller `dsh plugin --profile desktop add dsh-think-speed`.
Öppna menyn för en modell med resoneringsstöd för att se reglaget och hastighetsraden; ställ in Ultra-storlek/precision i sidopanelen Mer → Gruppdiskussion.
Den fria inferensbanan kräver lokal Bun på Windows (`~/.bun/bin/bun.exe`), utan att starta om DSH.

## Systemkrav

DeepSeek Harness Desktop och en modell som stöder resoneringsnivåer; lokal Bun valfritt för fri medlemsbana.

## Anteckningar

- Hastighetsvalet skickar inte OpenAI service_tier (DSH-adaptern har inget sådant fält); Super Fast begränsar verktyg, så växla tillbaka för filläsning eller shell-kommandon.
- Anpassad från Microqian2th/dsh-codex-effort-slider (MIT).

## Licens och erkännanden

[MIT](LICENSE); uppströms Microqian2th/dsh-codex-effort-slider är MIT.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](README.md)

