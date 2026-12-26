[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · **Čeština** · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Ovládání uvažování a rychlosti pro DSH

Ovládání hloubky uvažování a rychlosti ve stylu ChatGPT, přímo zabudované do výběru modelu DeepSeek Harness. Přizpůsobeno z Microqian2th/dsh-codex-effort-slider (MIT) se zachováním posuvníku uvažování a DOM mostu, doplněno o úrovně rychlosti skutečně měnící požadavky a skupinovou diskusi Ultra.

## Hlavní funkce

- Posuvník uvažování zrcadlí počet reasoning.efforts a defaultEffort z oficiální nabídky; bez vkládání, pokud model neumí uvažovat (fail-open)
- Čtyři skutečné úrovně rychlosti: Standard, Fast (o úroveň níže + připomínky nástrojů), Super Fast (nejnižší úroveň + nástroje omezeny na write/web_search/web_fetch), Ultra (skupinová diskuse)
- Od v1.10 Ultra vynucuje skupinovou diskusi: Lead přidělí role → členové odpovídají paralelně → aktuální model shrne; pohledy členů zůstávají ve sbaleném uvažování
- Základní úroveň brání eskalaci; ruční tažení vrátí rychlost na Standard; neúspěšní členové jsou nahrazeni se sledováním cooldownu a zálohou na oficiální stream

## Rychlý start

Nainstalujte `dsh-think-speed` z panelu pluginů DSH nebo `dsh plugin --profile desktop add dsh-think-speed`.
Otevřete nabídku modelu s podporou uvažování pro zobrazení posuvníku a řádku rychlosti; velikost/přesnost Ultra nastavíte v postranním panelu Více → Skupinová diskuse.
Bezplatná inference dráha vyžaduje lokální Bun na Windows (`~/.bun/bin/bun.exe`), bez restartu DSH.

## Systémové požadavky

DeepSeek Harness Desktop a model podporující míru uvažování; lokální Bun volitelný pro bezplatnou dráhu členů.

## Poznámky

- Volba rychlosti neodesílá OpenAI service_tier (adaptér DSH toto pole nemá); Super Fast omezuje nástroje, proto se před čtením souborů či příkazy shellu vraťte zpět.
- Přizpůsobeno z Microqian2th/dsh-codex-effort-slider (MIT).

## Licence a poděkování

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](README.md)

