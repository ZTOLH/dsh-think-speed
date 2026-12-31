[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Arrazoiketa eta Abiadura Kontrolak DSHrako

ChatGPT estiloko pentsamenduaren sakonera eta abiadura kontrolak DeepSeek Harness eredu-hautatzailean zuzenean txertatuta daude. Microqian2th/dsh-codex-effort-slider-etik (MIT) egokitua, bere arrazonamendu graduatzailea eta DOM zubia mantenduz, eskaerak benetan aldatzen dituzten abiadura-mailak gehi Ultra taldeko eztabaida gehituz.

## Berezitasunak

- Arrazoitzeko graduatzaileak menu ofizialaren arrazoibidea islatzen du. esfortzuak zenbatzen eta esfortzu lehenetsia; injekziorik ez ereduak arrazoirik ez duenean (porrot irekia)
- Benetako lau abiadura-maila: Estandarra, Azkarra (esfortzu bat txikiagoa + tresna abisuak), Super azkarra (ahalegin txikiena + idazteko/web_search/web_fetch-ra mugatutako tresnak), Ultra (talde eztabaida)
- v1.10 Ultra-k talde eztabaida indartzen du: liderrak rolak esleitzen ditu → kideek paraleloki erantzuten dute → egungo eredua sintetizatzen du; kideen iritziak arrazoibide tolesgarrietan geratzen dira
- Oinarrizko esfortzuak trinketa saihesten du; eskuzko graduatzailea arrastatu abiadura estandarrera berrezartzen du; huts egin duten kideak ordezkatu eta hoztearen jarraipena egiten da, korronte ofizialera itzuliz

## Azkar hasi

Instalatu `dsh-think-speed` DSH plugin paneletik edo `dsh plugin --profile desktop add dsh-think-speed`.
Ireki arrazonamendurako gai den eredu-menu bat graduatzailea eta abiadura errenkada ikusteko; konfiguratu Ultra tamaina/zehaztasuna alboko barran Gehiago → Taldeko eztabaida.
Doako inferentzia-bideak Bun lokala behar du Windows-en (`~/.bun/bin/bun.exe`), DSH berrabiarazi gabe.

## Beharrezkoak

DeepSeek Harness mahaigaina eta arrazoiketa ahaleginak onartzen dituen eredua; tokiko Bun aukerakoa doako kideen erreirako.

## Oharrak

- Abiadura hautaketak ez du OpenAI service_tier bidaltzen (DSH egokitzaileak ez du halako eremurik); Super Fast-ek tresnak mugatzen ditu, beraz, itzuli fitxategiak irakurtzeko edo shell komandoetara.
- Microqian2th/dsh-codex-effort-slider-etik (MIT) egokitua.

## Lizentzia eta kredituak

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

