[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Styring av resonering og hastighet for DSH

ChatGPT-lignende styring av tankedybde og hastighet, innebygd direkte i DeepSeek Harness' modellvelger. Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT) med bevart resoneringsskyver og DOM-bro, pluss hastighetsnivåer som faktisk endrer forespørsler og Ultra-gruppediskusjon.

## Hovedfunksjoner

- Resoneringsskyveren speiler antall reasoning.efforts og defaultEffort fra den offisielle menyen; ingen injeksjon når modellen mangler resonering (fail-open)
- Fire reelle hastighetsnivåer: Standard, Fast (ett nivå lavere + verktøypåminnelser), Super Fast (laveste nivå + verktøy begrenset til write/web_search/web_fetch), Ultra (gruppediskusjon)
- Fra v1.10 håndhever Ultra gruppediskusjon: Lead fordeler roller → medlemmer svarer parallelt → gjeldende modell oppsummerer; medlemsvisninger blir i sammenleggbar resonering
- Basenivå forhindrer eskalering; manuell dragning nullstiller hastigheten til Standard; mislykkede medlemmer erstattes med cooldown-sporing og reserve til offisiell strøm

## Hurtigstart

Installer `dsh-think-speed` fra DSH-pluginpanelet eller `dsh plugin --profile desktop add dsh-think-speed`.
Åpne menyen for en modell med resoneringsstøtte for å se skyveren og hastighetsraden; still inn Ultra-størrelse/-presisjon i sidepanelet Mer → Gruppediskusjon.
Den gratis inferensbanen krever lokal Bun på Windows (`~/.bun/bin/bun.exe`), uten å starte DSH på nytt.

## Systemkrav

DeepSeek Harness Desktop og en modell som støtter resoneringsnivåer; lokal Bun valgfri for gratis medlemsbane.

## Merknader

- Hastighetsvalget sender ikke OpenAI service_tier (DSH-adapteren har ikke dette feltet); Super Fast begrenser verktøy, så bytt tilbake før fillesing eller shell-kommandoer.
- Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT).

## Lisens og kredittering

[MIT](../../../LICENSE); oppstrøms Microqian2th/dsh-codex-effort-slider er MIT.

---

Alle detaljer, skjermbilder og tekniske notater finner du i [Fullstendig kinesisk dokumentasjon](../../../README.md)

