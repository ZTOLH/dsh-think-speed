[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls pre DSH

Ovládanie hĺbky myslenia a rýchlosti v štýle ChatGPT je vložené priamo do DeepSeek Harness modelového výberu. Adaptované z Microqian2th/dsh-codex-effort-slider (MIT), zachovávajúc jeho posuvník rozumu a DOM most, zatiaľ čo pridáva rýchlostné úrovne, ktoré skutočne menia požiadavky plus Ultra skupinovú diskusiu.

## Vytváranie

- Posuvník zdôvodnenia odráža zdôvodnenie oficiálnej ponuky. Úsilie sa počíta a predvolenéÚsilie; žiadna injekcia, keď model nemá zdôvodnenie (neotvorený)
- Štyri reálne úrovne rýchlosti: Standard, Fast (o jedno úsilie menej + pripomienky nástrojov), Super Fast (najmenšie úsilie + nástroje obmedzené na písanie / web_search / web_fetch), Ultra (skupina diskusie)
- Od verzie 1.10 Ultra presadzuje skupinovú diskusiu: vedúci pridelí úlohy → členovia odpovedajú paralelne → súčasný model syntetizuje; názory členov zostávajú v skladacom uvažovaní
- Základné napätie zabraňuje roztočeniu; ručný posuvník presúva rýchlosť na štandardnú; zlyhané členy sú nahradené a sledované počas ochladenia, s náhradou na oficiálny prúd

## Rýchly začiatok

Inštalovať `dsh-think-speed` z panelu doplnkov DSH alebo `dsh plugin --profile desktop add dsh-think-speed`.
Otvorte ponuku modelov so schopnosťou logického uvažovania, aby ste videli posuvný panel a riadok rýchlosti; nakonfigurujte Ultra veľkosť / presnosť v bočnom paneli Viac → Skupinná diskusia.
Bezplatná inferenčná dráha potrebuje lokálny Bun na Windows (`~/.bun/bin/bun.exe`), bez reštartovania DSH.

## Požiadavky

DeepSeek Harness desktop a model podporujúci úsilí o odôvodnenie; lokálny Bun voliteľný pre voľné členské pruhy.

## Poznámky

- Výber rýchlosti neposiela OpenAI service_tier (DSH adaptér nemá také pole); Super Fast obmedzuje nástroje, takže prepínajte späť pre čítanie súborov alebo príkazy shellu.
- Adaptované z Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

