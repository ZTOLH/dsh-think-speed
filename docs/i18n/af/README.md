[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Redeneer- en Snelheidbestuur vir DSH

ChatGPT-stilte diepte en snelheidbestuur ingebou in die DeepSeek Harness modelkeuzes. Aangepas vanaf Microqian2th/dsh-codex-effort-slider (MIT), met behoud van sy redeneerskal en DOM-brug, maar met verskille in snelheidsniveaus wat daadwerksaam veranderinge aan vrae veroorsaak en Ultra-groepbesprekings.

## Kenmerke

- Die redeneerskala spieël die aantal redeneerings.efforts en defaultEffort van die offisiële menu; geen inplasing as model redeneeringsondersteun nie (val op mislukking)
- Vier werklike snelheidsniveaus: Standaard, Snel (één effort laagere + hulpmiddelherinneringe), Super Snel (laagste effort + hulpmiddels beperk tot skryf/web_search/web_fetch), Ultra (groepbespreking)
- Sinds v1.10 is Ultra verplicht om groepbesprekings te hou: Leier toewys rolle → lede antwoord parallel → huidige model versamel; ledebesprekingsbalks bly in kollapsibele redeneer
- Baseline-effort voorkom ratcheting; handmatige skaalverplasing herstel snelheid na Standaard; mislukte lede word vervang en koeltyd gevolg, met valt terug na die offisiële stroom

## Vinnige begin

Installeer `dsh-think-speed` vanaf die DSH pluginpaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Oop ‘n modelmenu met redesvermogen om die skaal en spoedreeks te sien; konfigureer Ultra grootte/nuutheid onder sidebar Meer → Groepbespreking.
Die gratis inferenselane vereis lokaal Bun op Windows (`~/.bun/bin/bun.exe`), sonder herstart van DSH.

## Vereistes

DeepSeek Harness desktop en ‘n model wat redesvermogen ondersteun; lokaal Bun is optioneel vir die gratis lidlane.

## Notas

- Spoedkeuze stuur nie OpenAI service_tier (die DSH adapter het geen veld soos dit nie); Super Snel beperk tools, dus keer terug vir bestelle lees of skelsbevels.
- Aangepas van Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensie en krediete

[MIT](../../../LICENSE); die oorspronglike Microqian2th/dsh-codex-effort-slider is MIT.

---

Vir meer besonderhede, skermkiekies en volledige dokumentasie, sien die [Volledige vereenvoudigde Chinese LEES](../../../README.md)

