[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Denk- en snelheidsregeling voor DSH

ChatGPT-stijl regeling van denkdiepte en snelheid, direct ingebed in de modelkiezer van DeepSeek Harness. Aangepast van Microqian2th/dsh-codex-effort-slider (MIT), met behoud van de redeneerschuif en DOM-brug, plus snelheidsniveaus die werkelijk verzoeken wijzigen en Ultra-groepsdiscussie.

## Belangrijkste functies

- Redeneerschuif volgt het aantal reasoning.efforts en defaultEffort van het officiële menu; geen injectie wanneer het model geen redenering heeft (fail-open)
- Vier echte snelheidsniveaus: Standard, Fast (één inspanning lager + tool-herinneringen), Super Fast (laagste inspanning + tools beperkt tot write/web_search/web_fetch), Ultra (groepsdiscussie)
- Sinds v1.10 handhaaft Ultra groepsdiscussie: Lead wijst rollen toe → leden antwoorden parallel → huidige model sinthetiseert; ledweergaven blijven in samenvouwbare redenering
- Basisinspanning voorkomt ratcheting; handmatig slepen zet snelheid terug naar Standard; mislukte leden worden vervangen en cooldown bijgehouden, met terugval naar de officiële stream

## Snel aan de slag

Installeer `dsh-think-speed` via het DSH-pluginpaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Open het menu van een model met redeneerondersteuning om de schuif en snelheidsrij te zien; stel Ultra-grootte/precisie in via zijbalk Meer → Groepsdiscussie.
De gratis inferentielane vereist lokaal Bun op Windows (`~/.bun/bin/bun.exe`), zonder DSH te herstarten.

## Systeemvereisten

DeepSeek Harness Desktop en een model dat redeneerinspanning ondersteunt; lokaal Bun optioneel voor gratis ledenlane.

## Opmerkingen

- Snelheidskeuze verstuurt geen OpenAI service_tier (de DSH-adapter heeft dat veld niet); Super Fast beperkt tools, schakel dus terug voor bestandslezing of shell-opdrachten.
- Aangepast van Microqian2th/dsh-codex-effort-slider (MIT).

## Licentie & bronvermelding

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

Alle details, schermafbeeldingen en technische notities vindt u in [Volledige Chinese documentatie](../../../README.md)

