[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reason & Speed Controls fu DSH

ChatGPT-style denking depth and speed controls embedded directly in the DeepSeek Harness model picker. Adapted from Microqian2th/dsh-codex-effort-slider (MIT), keeping its reasoning slider and DOM bridge while adding speed levels that really change requests plus Ultra group discussion.

## Feiti

- A reti-anuigi-slider e meki a ofisièl menu fu de wan mirror fu den rasonering.efforts count nanga defaultEffort; no inijitie te na model no abi rasonerings (fail-open)
- Futu realti-snelheidsnivo' s: Standaard, Fasi (wan efor + gereedschap heriman), Super Fasi(leefste efor+gereedschap beperkt tot schrijven/web_zoeken/ web_fetch), Ultra (groep discussie)
- Fu di v1.10 Ultra e meki taki a grupu-diskushon de: A leiding gi roli → den brada e piki na ini parallel → a deki-ati fu a fosi model e kon; den pikin no man si san den brada wani
- Basisline effort prevents ratcheting; manual slider drag reset speed to Standard; failed members are substituted and cooldown-tracked, with fallback to the official stream

## Start

Installeer `dsh-think-speed` vanuit het DSH-pluginpaneel of `dsh plugin --profile desktop add dsh-think-speed`.
Meki wan model-menu di e sori a retidu fu den sani de, fu si a glider èn a fasi; konfiguré Ultra size/precision na ini a seibara More → Group Discussion.
A Free Inference Lane abi fanowdu wan lokal Bun na Windows (`~/.bun/bin/bun.exe`), no musu restart DSH.

## Reki

DeepSeek Harness desktop and a model supporting reasoning efforts; local Bun optional for free member lane.

## Noti

- A seleksi fu wiwiri no e tyari OpenAI service_tier kon (a DSH-adapter no abi so wan feti). Super Wiwiri e meki den waktiman tan na ini a pipel.
- Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Credits

[MIT](../../../LICENSE); a Microqian2th/dsh-codex-effort-slider fu na afo ben de MIT.

---

Fu moro deki-ati, screenshots nanga furu tra sani, luku a wiki fu [Futu Simplified Chinese README](../../../README.md)

