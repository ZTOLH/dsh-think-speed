[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Styring af ræsonnering og hastighed til DSH

ChatGPT-lignende styring af tanke dybde og hastighed, indlejret direkte i DeepSeek Harness' modelvælger. Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT) med bevaret ræsonneringsskyder og DOM-bro, plus hastighedsniveauer der reelt ændrer forespørgsler og Ultra-gruppediskussion.

## Hovedfunktioner

- Ræsonneringsskyderen spejler antallet af reasoning.efforts og defaultEffort fra den officielle menu; ingen indsprøjtning når modellen ikke ræsonnerer (fail-open)
- Fire reelle hastighedsniveauer: Standard, Fast (et niveau lavere + værktøjspåmindelser), Super Fast (laveste niveau + værktøjer begrænset til write/web_search/web_fetch), Ultra (gruppediskussion)
- Siden v1.10 håndhæver Ultra gruppediskussion: Lead fordeler roller → medlemmer svarer parallelt → aktuel model sammenfatter; medlemsvisninger forbliver i sammenfoldelig ræsonnering
- Basalniveau forhindrer eskalering; manuel trækning nulstiller hastigheden til Standard; fejlede medlemmer erstattes med cooldown-sporing og reserve til officiel strøm

## Hurtig start

Installér `dsh-think-speed` fra DSH-pluginpanelet eller `dsh plugin --profile desktop add dsh-think-speed`.
Åbn menuen for en model med ræsonneringsstøtte for at se skyderen og hastighedsrækken; indstil Ultra-størrelse/præcision i sidepanelet Mere → Gruppediskussion.
Den gratis inferensbane kræver lokal Bun på Windows (`~/.bun/bin/bun.exe`), uden at genstarte DSH.

## Systemkrav

DeepSeek Harness Desktop og en model der understøtter ræsonneringsniveauer; lokal Bun valgfri til gratis medlemsbane.

## Noter

- Hastighedsvalget sender ikke OpenAI service_tier (DSH-adapteren har ikke det felt); Super Fast begrænser værktøjer, så skift tilbage før fillæsning eller shell-kommandoer.
- Tilpasset fra Microqian2th/dsh-codex-effort-slider (MIT).

## Licens og kreditering

[MIT](../../../LICENSE); opstrøms Microqian2th/dsh-codex-effort-slider er MIT.

---

Alle detaljer, skærmbilleder og tekniske noter finder du i [Fuld kinesisk dokumentation](../../../README.md)

