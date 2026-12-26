[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Vernuwing en spoedbeheer vir DSH

ChatGPT-styl denke diepte en spoed beheer direk ingeboude in die DeepSeek Harness model kiesers. aangepas van Microqian2th / dsh-codex-inspan-slider (MIT), hou sy redenering slider en DOM brug terwyl die toevoeging van spoed vlakke wat werklik verander versoeke plus Ultra groep bespreking.

## Kenmerke

- Vernuwing glisbord weerspieël die resensies van die amptelike spyskaart. pogings tel en verstekGeweld; geen inspuiting wanneer die model nie redenasie het nie (geopen nie)
- Vier werklike spoedvlakke: Standard, Fast (een poging minder + gereedskap herinnerings), Super Fast (minder poging + gereedskap beperk tot skryf / web_search/web_fetch), Ultra (groepbespreking)
- Sedert v1.10 Ultra dwing groepbespreking: Leier toeken rolle → lede antwoord in parallel → huidige model sintetiseer; lid sienings bly in kollapsible redenasie
- Basiese poging voorkom ratcheting; handmatige skuif dra spoed resets om Standard; mislukte lede vervang en koel-down spoor, met terugval na die amptelike stroom

## Vinnige begin

Installeer `dsh-think-speed` van die DSH-plugin paneel of `dsh plugin --profile desktop add dsh-think-speed`.
Maak 'n redenasie-geaktiveerde model spyskaart oop om die skuifbord en spoed ry te sien; instel Ultra grootte / akkuraatheid onder sybalk Meer → Groepbespreking.
Die vrye afleidingsbaan benodig plaaslike Bun op Windows (`~/.bun/bin/bun.exe`), sonder om DSH te herlaai.

## Vereistes

DeepSeek Harness lessenaar en 'n model ondersteun redenasie pogings; plaaslike Bun opsioneel vir gratis lid lane.

## Notas

- Spoedkeuse stuur nie OpenAI service_tier (die DSH-adapter het geen sulke veld nie); Super Fast beperk gereedskap, dus skakel terug vir lêerlesings of shellbevele.
- Aanpas van Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensie en krediete

[MIT](../../../LICENSE); stroombaan Microqian 2th / dsh-codex-inspan-slider is MIT.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

