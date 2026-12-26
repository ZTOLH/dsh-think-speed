[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Styrning av resonering och hastighet för DSH

ChatGPT-liknande styrning av tanke Djup och hastighet, inbäddad direkt i DeepSeek Harness modellväljare. Anpassad från Microqian2th/dsh-codex-effort-slider (MIT) med bevarat resoneringsreglage och DOM-brygga, plus hastighetsnivåer som faktiskt ändrar förfrågningar och Ultra-gruppdiskussion.

## Huvudfunktioner

- Resoneringsreglaget speglar antalet reasoning.efforts och defaultEffort från officiella menyn; ingen injektion när modellen saknar resonering (fail-open)
- Fyra riktiga hastighetsnivåer: Standard, Fast (en nivå lägre + verktygspåminnelser), Super Fast (lägsta nivå + verktyg begränsade till write/web_search/web_fetch), Ultra (gruppdiskussion)
- Sedan v1.10 genomdriver Ultra gruppdiskussion: Lead fördelar roller → medlemmar svarar parallellt → aktuell modell sammanfattar; medlemsvyer ligger kvar i sammanfällbar resonering
- Basnivå förhindrar eskalering; manuell dragning återställer hastigheten till Standard; misslyckade medlemmar ersätts med cooldown-spårning och reserv till officiell ström

## Snabbstart

Installera `dsh-think-speed` från DSH-pluginpanelen eller `dsh plugin --profile desktop add dsh-think-speed`.
Öppna menyn för en modell med resoneringsstöd för att se reglaget och hastighetsraden; ställ in Ultra-storlek/precision i sidopanelen Mer → Gruppdiskussion.
Den fria inferensbanan kräver lokal Bun på Windows (`~/.bun/bin/bun.exe`), utan att starta om DSH.

## Systemkrav

DeepSeek Harness Desktop och en modell som stöder resoneringsnivåer; lokal Bun valfritt för fri medlemsbana.

## Anteckningar

- Hastighetsvalet skickar inte OpenAI service_tier (DSH-adaptern har inget sådant fält); Super Fast begränsar verktyg, så växla tillbaka för filläsning eller shell-kommandon.
- Anpassad från Microqian2th/dsh-codex-effort-slider (MIT).

## Licens och erkännanden

[MIT](../../../LICENSE); uppströms Microqian2th/dsh-codex-effort-slider är MIT.

---

Alla detaljer, skärmbilder och tekniska anteckningar finns i [Fullständig kinesisk dokumentation](../../../README.md)

