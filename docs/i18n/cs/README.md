[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Podrobnosti, snímky obrazovky a technické poznámky najdete v [Úplná čínská dokumentace](../../../README.md)

