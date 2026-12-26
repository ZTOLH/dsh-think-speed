[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reasoning & Speed Controls for DSH

ChatGPT-style thought depth and speed controls embedded directly in the DeepSeek Harness model picker. Adapted from Microqian2th/dsh-codex-effort-slider (MIT), keeping its reasoning slider and DOM bridge while adding speed levels that truly change requests plus Ultra group discussion.

## Feature

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- 4 real speed level: Standard, Fast (one effort lower + tool reminders), Super Fast (lowest effort + tools restricted to write/web_search/web _fetch), Ultra (group discussion)
- From v1.10 Ultra i mekem diskusyon blong grup: Lead i givim rol → members oli ansa parallel → current model i sintesis; member i no save kasem arguments
- Baseline effort i mekem se no gat ratcheting; manual slider drag i resets speed to Standard; failed members are substituted and cooldown-tracked, with fallback to the official stream

## Start

Instalem `dsh-think-speed` from the DSH plugin panel or `dsh plugin --profile desktop add dsh-think-speed`.
Open a reasoning-capable model menu to see the slider and speed row; configure Ultra size/precision under sidebar More → Group Discussion.
Free inference lane i no save mekem se DSH i restart, mo i gat wan local bun on Windows (`~/.bun/bin/bun.exe`).

## Requirements

DeepSeek Harness desktop mo wan model we i mekem argument blong; local Bun optional for free member lane.

## Not blong

- Seleksion blong speed i no send OpenAI service_tier (DSH adapter i no gat sem field); Super Fast i resets tools, so switch back for file reads or shell commands.
- Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi mo Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

For more details, screenshots and full documentation, see the [Full Simplified Chinese README](../../../README.md)

