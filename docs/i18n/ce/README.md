[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reasoning & Speed Controls for DSH — Размышление и управление скоростью для ДШ

ChatGPT-style thinking depth and speed controls inbed directly into the DeepSeek Harness model picker.Adapted from Microqian2th/dsh-codex-effort-slider (MIT), keeping its reasoning slider and DOM bridge while adding speed levels that really change requests plus Ultra group discussion.

## Функции

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open) - 10.04.2016
- Четири реални нива на брзина: Стандартен, Фаст (еден напор понизок + алат напомнувања), Супер-Фаст (најмаленко напор + инструменти ограничено да пишува/web_search/web _fetch), Ultra (група дискуссия)
- Since v1.10 Ultra enforces group discussion: Lead assigns roles → members answer in parallel → current model synthesizes; member views stay in collapsible reasoning
- Baseline effort prevents ratcheting; manual slider drag reset speed to Standard; failed members are substituted and cooldown-tracked, with fallback to the official stream

## Quick Start

Install `dsh-think-speed` from the DSH plugin panel or `dsh plugin --profile desktop add dsh-think-speed`.
Ahwa a ra'yin-kapabl model menu da wa'i slider and speed row; configure Ultra size/precision under sidebar More → Group Discussion.
La libre inferencia lane necesita local Bun on Windows (`~/.bun/bin/bun.exe`), sin reiniciar DSH.

## Рекомендации

DeepSeek Harness desktop and a model supporting reasoning efforts; local Bun optional for free member lane.

## Ноты

- Speed selection no send OpenAI service_tier (the DSH adapter has no such field); Super Fast restricts tools, so switch back for file reads or shell commands.
- Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## Licence & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

For more details, screenshots and full documentation, see the Detailed description of this page. [Simplified Chinese README](../../../README.md)

