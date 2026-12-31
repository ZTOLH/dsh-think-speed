[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Arrazoiketa eta abiadura kontrolak DSHrentzat

ChatGPT estiloko pentsamendu sakonera eta abiadura kontrolak zuzenean DeepSeek Harness eredu hautaketan txertatuta. Microqian2th/dsh-codex-effort-slider (MIT) -tik egokitua, bere arrazoimendu irristagailua eta DOM zubia mantenduz, benetan eskaerak aldatzen dituzten abiadura mailak gehituz eta Ultra taldeko eztabaida.

## Berezitasunak

- Arrazoitze irristagailuak menu ofizialaren arrazoibidea islatzen du. ahaleginak zenbatu eta ezarritako ahalegina; injekziorik ez dago ereduari arrazoibiderik falta zaionean (ez-ireki)
- Lau benetako abiadura maila: Standard, Fast (ahalegin bat gutxiago + erremintak gogorarazten ditu), Super Fast (ahalik eta ahalik eta gutxienekoa + idazteko / web_search / web_fetch mugatuta dauden tresnak), Ultra (talde eztabaida)
- 1.10tik aurrera Ultra talde-eztabaida indartzen du: liderrak rolak esleitzen ditu → kideek paraleloan erantzuten dute → egungo eredua sintetizatzen da; kideen iritziak arrazoibide tolesgarrian geratzen dira
- Oinarrizko esfortzua ratcheting saihesten du; eskuzko deslizatzaile erakarpena abiadura berriz ezartzen da Standard; huts egindako kideak ordezkatu eta cooldown-tracked dira, fallback stream ofiziala

## Azkar hasi

Instalatu `dsh-think-speed` DSH plugin panel edo `dsh plugin --profile desktop add dsh-think-speed`.
Ireki arrazoitzeko gaitasuna duen eredu-menua irristagailua eta abiadura lerroa ikusteko; Ultra tamaina / zehaztasuna konfiguratzea alboko barran gehiago → Talde eztabaida.
Inferentziako ibilbide askeak Windows-en Bun lokala behar du (`~/.bun/bin/bun.exe`), DSH berrabiarazi gabe.

## Beharrezkoak

DeepSeek Harness mahaigain eta arrazoiketa ahaleginak laguntzeko eredu bat; Bun lokala aukerako da bazkideen ibilbide askeetarako.

## Oharrak

- Abiadura aukeraketa ez du bidaltzen OpenAI service_tier (DSH egokitzaileak ez du horrelako eremua); Super Azkarrak tresnak mugatzen ditu, beraz aldatu fitxategi irakurketak edo shell aginduak.
- Microqian2th/dsh-codex-effort-slider (MIT) -tik egokitua

## Lizentzia eta kredituak

[MIT] ((LICENSE); eta hortik gora Microqian2th/dsh-codex-effort-slider MIT da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

