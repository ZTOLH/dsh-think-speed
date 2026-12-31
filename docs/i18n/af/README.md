[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Redenering en spoedbeheer vir DSH

ChatGPT-styl dink diepte en spoed beheer direk ingebed in die DeepSeek Harness model picker. Aangepas van Microqian2th/dsh-codex-moeite-skuifbalk (MIT), hou sy redenasie skuifbalk en DOM brug terwyl die toevoeging van spoed vlakke wat werklik verander versoeke plus Ultra groep bespreking.

## Kenmerke

- Rede skakelaar weerspieël die amptelike spyskaart se rede. pogings tel en standaard inspanning; geen inspuiting wanneer die model ontbreek redenering (mislukte oop)
- Vier werklike spoedvlakke: Standard, Fast (een poging laer + gereedskap herinneringe), Super Fast (laaste poging + gereedskap beperk tot skryf / web_search / web_fetch), Ultra (groepbespreking)
- Sedert weergawe 1.10 dwing Ultra groepsbespreking: Leierskap ken rolle toe → lede antwoord in parallel → huidige model sintetiseer; lid se sienings bly in opvoubare redenasie
- Basiese inspanning voorkom ratcheting; handmatige skuifdrag stel spoed terug na Standard; gebrekkige lede word vervang en afkoel-getraceer, met fallback na die amptelike stroom

## Vinnige begin

Installeer `dsh-think-speed` van die DSH plugin paneel of `dsh plugin --profile desktop add dsh-think-speed`.
Maak 'n model-menu oop om die skuifknoppie en snelheidsreël te sien; stel Ultra grootte/presisie op onder sybalk Meer → Groepbespreking.
Die vrye gevolgtrekking baan vereis plaaslike Bun op Windows (`~/.bun/bin/bun.exe`), sonder die herlaai van DSH.

## Vereistes

DeepSeek Harness lessenaar en 'n model ondersteunende redenasie pogings; plaaslike Bun opsioneel vir gratis lid lane.

## Notas

- Spoed seleksie stuur nie OpenAI service_tier (die DSH adapter het nie so 'n veld); Super Fast beperk gereedskap, dus skakel terug vir lêer lees of dop opdragte.
- Aangepas uit Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensie en krediete

[MIT](../../../LICENSE); stroomop Microqian2th/dsh-codex-effort-slider is MIT.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

