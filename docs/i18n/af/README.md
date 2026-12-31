[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-dink-spoed — Redenering en spoedkontroles vir DSH

ChatGPT-styl denkdiepte en spoedkontroles wat direk in die DeepSeek Harness-modelkieser ingebed is. Aangepas vanaf Microqian2th/dsh-codex-effort-slider (MIT), behou sy redenasieskuifbalk en DOM-brug terwyl spoedvlakke bygevoeg word wat versoeke regtig verander plus Ultra-groepbespreking.

## Kenmerke

- Redeneringsglyer weerspieël die amptelike spyskaart se redenasie.pogings tel en verstekInspanning; geen inspuiting wanneer die model nie redenasie het nie (faal-oop)
- Vier werklike spoedvlakke: Standaard, Vinnig (een poging laer + gereedskapherinneringe), Super Vinnig (laagste poging + gereedskap beperk tot skryf/web_search/web_fetch), Ultra (groepbespreking)
- Sedert v1.10 Ultra dwing groepbespreking af: Lood ken rolle toe → lede antwoord parallel → huidige model sintetiseer; lidstandpunte bly in opvoubare redenasie
- Basislynpoging voorkom ratcheting; handmatige skuifsleep stel spoed terug na Standaard; mislukte lede word vervang en afgekoel word nagespoor, met terugval na die amptelike stroom

## Vinnige begin

Installeer `dsh-think-speed` vanaf die DSH-inproppaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Maak 'n redeneerbare modelkieslys oop om die skuifbalk en spoedry te sien; stel Ultra-grootte/presisie in onder sybalk Meer → Groepbespreking.
Die gratis afleidingsbaan benodig plaaslike Bun op Windows (`~/.bun/bin/bun.exe`), sonder om DSH te herbegin.

## Vereistes

DeepSeek Harness lessenaar en 'n model wat redenasiepogings ondersteun; plaaslike Bun opsioneel vir gratis lid laan.

## Notas

- Spoedkeuse stuur nie OpenAI service_tier nie (die DSH-adapter het nie so 'n veld nie); Super Fast beperk gereedskap, so skakel terug vir lêerlees of dopopdragte.
- Aangepas vanaf Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensie en krediete

[MIT](../../../LICENSE); stroomop Microqian2th/dsh-codex-effort-slider is MIT.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

