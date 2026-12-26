[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Rozum a rýchlosť riadenia DSH

Kontrola hĺbky a rýchlosti myslenia v štýle ChatGPT priamo zabudovaná do vyberateľa modelu DeepSeek Harness. Adaptovaný z Microqian2th / dsh-codex-effort-slider (MIT), zachováva svoj rozumujúci slizák a DOM most pri pridaní úrovní rýchlosti, ktoré skutočne menia požiadavky plus Ultra skupinové diskusie.

## Vytváranie

- Rozumný posun odráža rozumu oficiálneho menu.Súsilie sa počítajú a nepovinná Úsilie; žiadne injekcie, keď vzorku chýba rozumu (neotvorené)
- Štyria skutočné stupne rýchlosti: Standard, Fast (jedna snaha nižšia + pripomienky na nástroje), Super Fast (najnižší úsilie + nástroje obmedzené na písanie/web_search/web_fetch), Ultra (grupová diskusia)
- Odkiaľ v1.10 Ultra presadzuje skupinové diskusie: Lead prideľuje úlohy → členovia odpovedajú paralelne → súčasný model syntézuje; názory členov zostávajú vo zložiteľnom rozumu
- Výsledky sú:

## Rýchly začiatok

Nainstalovať `dsh-think-speed` z panelu doplnkov DSH alebo `dsh plugin --profile desktop add dsh-think-speed`.
Otvorte menu modelov, ktoré sú schopné uvažovať, aby ste videli reťazce prehľadávača a rýchlosti; nastaviť veľkosť / presnosť Ultra v vedľajšej časti More → Diskusia skupiny.
V rámci voľného vyvodenia je potrebný lokálny Bun na Windows (`~/.bun/bin/bun.exe`), bez restartovania DSH.

## Požiadavky

DeepSeek Harness desktop a model podporujúci úsilí rozumu; lokálny Bun je voliteľný pre voľné členské uličky.

## Poznámky

- Výber rýchlosti neposiela OpenAI service_tier (adapter DSH nemá takéto pole); Super Fast obmedzuje nástroje, takže prečítanie súborov alebo príkazy shell sa vráti späť.
- Pripôsobený z Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia a kreditné prostriedky

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Ďalšie podrobnosti, screenshoty a úplná dokumentácia nájdete v [Úplné zjednodušené čínske čítačky](../../../README.md)

