[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reekens en haaste kontroles vaan DSH

ChatGPT-stijl reekens diepte en haaste kontroles ingebed in de DeepSeek Harness modelpicker. Aangepaste vaan Microqian2th/dsh-codex-effort-slider (MIT), met ‘t reekens slider en DOM-brug behoude, mei haaste niveaus wat eetige veranderingen in vragen bringe plus Ultra groep bespreking.

## Funksjes

- De reekens slider spiegele de officiële menu’s reekens.efforts teller en defaultEffort; gein injectie wèrde wèrke wèn de model reekens neet (fail-open)
- Veur reele haaste niveaus: Standard, Fast (één inzichte lètter + toolherinnering), Super Fast (laagste inzichte + tools beperkt tot schrijven/web_search/web_fetch), Ultra (groep bespreking)
- Sjèr v1.10 Ultra eet groep bespreking: Leidert toetse rolle → leden antwoorde parallell → huidige model sintese; leden weergave blijve in de kloppelbare reekens
- Baseline inzichte voorkomt ratcheting; handmatige slider trekke reset haaste tot Standard; mislètende leden zjèr vervang en koel-down gevolg, met fallback oonder de officiële stream

## Snelstart

Installeer `dsh-think-speed` vaan de DSH pluginpaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Open in ‘reasoning-capable model menu’ de slider en speed row zien; kieke Ultra size/precision op ‘More’ → ‘Group Discussion’.
De free inference lane heet lokal Bun op Windows (`~/.bun/bin/bun.exe`), zjeut dèk DSH herstart.

## Fersiken

DeepSeek Harness desktop en ‘model’ wat reasoning in ‘effort’ steunt; lokal Bun is optiònske foar de free member lane.

## Notysje

- Speed selectie sende nei OpenAI service_tier (DSH adapter heet gein zoechfied); Super Fast beperk tool, dus kieke heet baeck op file reads of shell commands.
- Aangepaun vaan Microqian2th/dsh-codex-effort-slider (MIT).

## Lisinsje en tankbewiis

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

