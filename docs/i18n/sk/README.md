[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Zdôvodnenie a ovládanie rýchlosti pre DSH

Ovládanie hĺbky a rýchlosti myslenia v štýle ChatGPT zabudované priamo do výberu modelu DeepSeek Harness. Prispôsobené z Microqian2th/dsh-codex-effort-slider (MIT), pričom sa zachoval jeho posúvač uvažovania a most DOM, pričom sa pridali úrovne rýchlosti, ktoré skutočne menia požiadavky, plus skupinová diskusia Ultra.

## Vytváranie

- Posuvník Reasoning odzrkadľuje oficiálnu ponuku argumenting.efforts count a defaultEffort; žiadna injekcia, keď modelu chýba odôvodnenie (fail-open)
- Štyri úrovne skutočnej rýchlosti: Štandardná, Rýchla (o jedno úsilie nižšie + pripomenutia nástrojov), Super rýchla (najnižšia námaha + nástroje obmedzené na zápis/web_search/web_fetch), Ultra (skupinová diskusia)
- Od verzie 1.10 Ultra presadzuje skupinovú diskusiu: Vedúci priraďuje roly → členovia odpovedajú paralelne → syntetizuje aktuálny model; názory členov zostávajú v skladacom uvažovaní
- Základné úsilie bráni rohateniu; manuálne potiahnutie posúvača obnoví rýchlosť na štandardnú; neúspešní členovia sú nahradení a sledovaní cooldown, s návratom k oficiálnemu streamu

## Rýchly začiatok

Nainštalujte `dsh-think-speed` z panelu doplnkov DSH alebo `dsh plugin --profile desktop add dsh-think-speed`.
Otvorte ponuku modelu s možnosťou uvažovania, aby ste videli posúvač a riadok rýchlosti; konfigurovať ultra veľkosť/presnosť pod bočným panelom Viac → Skupinová diskusia.
Voľný inferenčný pruh potrebuje lokálny Bun v systéme Windows (`~/.bun/bin/bun.exe`) bez reštartovania DSH.

## Požiadavky

DeepSeek Harness desktop a model podporujúci snahy o uvažovanie; miestne Bun voliteľné pre voľný člen pruhu.

## Poznámky

- Výber rýchlosti neposiela OpenAI service_tier (adaptér DSH takéto pole nemá); Super rýchly obmedzuje nástroje, takže prepnite späť na čítanie súborov alebo príkazy shellu.
- Upravené z Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

