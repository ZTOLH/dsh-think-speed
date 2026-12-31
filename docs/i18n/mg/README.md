[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Fandresen-dahatra & Fanaraha-maso ny hafainganam-pandeha ho an'ny DSH

ChatGPT-style fisainana lalina sy ny hafainganam-pandeha fanaraha-maso tafiditra mivantana ao amin'ny DeepSeek Harness modely picker. Nifanaraka tamin'ny Microqian2th / dash-codex-ezaka-slider (MIT), mitandrina ny antony manosika slider sy DOM tetezana raha manampy haingam-pandehan'ny izay tena manova fangatahana miampy Ultra vondrona fifanakalozan-kevitra.

## Endri-javatra

- Mitovy amin'ny fomba fijerin'ny sakafo ofisialy ny fomba fijeriny. isaina ny ezaka sy ny defaultEffort; tsy misy tsindrona rehefa tsy manana antony ny modely (tsy misokatra)
- Efatra tena haingam-pandeha ambaratonga: Standard, Fast (ny ezaka iray ambany + fitaovana fampahatsiahivana), Super Fast (ambany indrindra ezaka + fitaovana voafetra ny manoratra / web_search / web_fetch), Ultra (vondrona fifanakalozan-kevitra)
- Hatramin'ny v1.10 Ultra dia manery ny fifanakalozan-kevitra amin'ny vondrona: Manome andraikitra ny mpitarika → mamaly miaraka ireo mpikambana → mamintina ny maodely ankehitriny; mijanona ao anaty fisainana azo ovaina ny fomba fijerin'ireo mpikambana
- Baseline ezaka misoroka ratcheting; tanana slider drag resets hafainganam-pandeha ho Standard; tsy nahomby mpikambana dia nosoloina sy cooldown-nanaraka, amin'ny fallback ny ofisialy renirano

## Manomboka haingana

Ampidiro ny `dsh-think-speed` avy amin'ny tontonana plug-in DSH na `dsh plugin --profile desktop add dsh-think-speed`.
Sokafy ny menio misy modely afaka misaina mba hahitana ny slider sy ny laharana hafainganam-pandeha; amboary ny haben'ny Ultra / fametrahana mazava tsara eo ambanin'ny sidebar More → Fifanakalozan-kevitra amin'ny vondrona.
Ny làlan'ny inference maimaim-poana dia mila Bun eo an-toerana amin'ny Windows (`~/.bun/bin/bun.exe`), tsy misy famerenana ny DSH.

## Fepetra takiana

DeepSeek Harness birao sy modely manohana ny ezaka fisainana; Bun eo an-toerana tsy voatery ho an'ny mpikambana malalaka.

## Fanamarihana

- Tsy mandefa ny OpenAI service_tier (ny adaptatera DSH tsy manana saha toy izany); Super Fast dia mametra ny fitaovana, noho izany miverena any aoriana ho an'ny famakiana rakitra na baiko shell.
- Mifanaraka amin'ny Microqian2th/dsh-codex-effort-slider (MIT).

## Fahazoan-dàlana sy trosa

[MIT](../../../LICENSE); ny Microqian2th/dsh-codex-effort-slider any ambony dia MIT.

---

Raha mila tsipiriany bebe kokoa, sary sy antontan-taratasy feno dia jereo ny [Famakiana feno amin'ny teny sinoa tsotra](../../../README.md)

