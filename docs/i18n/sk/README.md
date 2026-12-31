[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Ovládanie úsudku a rýchlosti pre DSH

Ovládanie hĺbky a rýchlosti myslenia v štýle ChatGPT integrované priamo do výberu modelu DeepSeek Harness. Adaptované z Microqian2th/dsh-codex-effort-slider (MIT), zachováva jeho škálu úsudku a DOM prenos, pričom pridáva rýchlosti, ktoré skutočne ovplyvňujú požiadavky, aj skupinové diskusie Ultra.

## Vytváranie

- Škála úsudku zodpovedá počtu hodnôt reasoning.efforts a defaultEffort of oficálneho menu; bez injekcie pri modeloch, ktoré neobsahujú úsilie (zabezpečené ovládanie)
- Štyri skutočné rýchlosti: Standard, Rýchle (o jednu úroveň nižšia úroveň + upozornenia na nástroje), Super Rýchle (najnižšia úroveň + nástroje obmedzené na napísanie/web_search/web_fetch), Ultra (skupinová diskusia)
- Od verzie v1.10 je Ultra založený na skupinovej diskusii: Hlavný člen priradí roly → členi odpovedajú súčasne → aktuálny model syntetizuje; zobrazenie členov zostáva v zohľadnení zhrnutia úsudku
- Základná úroveň úsudku zabráni rastu; ručné pohybom škály obnoví rýchlosť na Standard; chybné členy sú nahradené a sledované v časovom odstave, s automatickým prechodom k oficiálnej stream

## Rýchly začiatok

Inštalujte `dsh-think-speed` z panelu pluginov DSH alebo `dsh plugin --profile desktop add dsh-think-speed`.
Otvoríte menu modelu s schopnosťou rozumovania, aby ste videli škálu a riadok rýchlosti; nastavte veľkosť alebo presnosť Ultra v sekcií "Ďalšie" → "Skupina diskusie".
Bezplatná cesta pre inferečné úlohy vyžaduje lokálny Bun na Windows (`~/.bun/bin/bun.exe`), bez restartu DSH.

## Požiadavky

DeepSeek Harness desktop a model, ktorý podporuje úsudkové úlohy; lokálny Bun je voľný pre bezplatnú cestu člena.

## Poznámky

- Výber rýchlosti neodosielá službu OpenAI service_tier (adapter DSH nemá tento políčko); Super Fast obmedzuje nástroje, takže sa vráťte na čítanie súborov alebo spustenie príkazov.
- Adaptované z Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); pôvodný Microqian2th/dsh-codex-effort-slider je pod MIT licenciou.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

