[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-Pensatzeko abiadura ⁇ Arrazoibideak eta Abiadura Kontrolak

ChatGPT-estiloan pentsamendu sakontasuna eta abiadura kontrolak DeepSeek Harness ereduaren hautaketagailuan zuzenean txertatuta. Microqian2th/dsh-codex-effort-sliderretik (MIT) egokituta, arrazoimendua mugitzeko sliderra eta DOM zubiak mantentzen dituzten bitartean abiadura mailak gehitzen dituzte benetan eskaerak aldatzen dituztenak gehi Ultra taldekako eztabaida.

## Berezitasunak

- Arrazoibide lerroak menua ofizialaren arrazoibidea islatu du. ahaleginak kontatu eta huts egin da Ahalegin; ereduak arrazoibiderik ez badu, ez dago injekziorik (ez da irekita)
- Lau abiadura-maila erreal: Standard, Fast (esfortzu bat gutxiago + tresna gogorarazpenak), Super Fast (espertza txikiagoa + idatzi/web_search/web_fetch mugatuta dauden tresnak), Ultra (talde-diskusioa)
- Ultra-k talde-diskusioa indartzen duenez: liderrak rolak ematen ditu → kideek paraleloan erantzuten dute → egungo eredua sintetizatzen da; kideen ikuspegiak arrazoibide kolapsagarrian geratzen dira
- Oinarrizko saiakera ez da errotatze bat; eskuzko mugikorra mugitzeko abiadura berreskuratzen da Standarderaino.

## Azkar hasi

Instalatu `dsh-think-speed` DSH plugin panel edo `dsh plugin --profile desktop add dsh-think-speed`-tik.
Ireki eredu-menua arrazoibideak egiteko, irristakorra eta abiadura lerroa ikusteko. Konfiguratzeko Ultra tamaina/prezientzia albo-panelean Gehiago → Talde-eztabaida.
Irudiketa librearen bidea behar da Windows-eko Local Bun (`~/.bun/bin/bun.exe`), DSH birraikitzeari utzi gabe.

## Beharrezkoak

DeepSeek Harness mahaigaia eta arrazoizko ahaleginak laguntzen dituen eredu bat; bertako Bun aukerako kide doako bidearen aldean.

## Oharrak

- Abiadura aukeraketa ez du OpenAI service_tier bidaltzen (DSH eraldagailuak ez du horrelako eremu bat); Super Fast tresna mugatzen ditu, beraz, itzuli fitxategi irakurketarako edo shell aginduetarako.
- Microqian2th/dsh-codex-effort-sliderretik egokitu da.

## Lizentzia eta kredituak

[MIT](../../../LICENSE); Microqian2th/dsh-codex-esfortzu-slidea MIT da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

