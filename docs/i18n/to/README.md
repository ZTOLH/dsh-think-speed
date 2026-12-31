[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

#  ⁇ Reasoning & Speed Controls for DSH

 ⁇ ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Adapted from Microqian2th/dsh-codex-effort-slider (MIT), keeping its reasoning slider and DOM bridge while adding speed levels that really change requests plus Ultra group discussion.

## Faka'aonga'i

-  ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ 🏼 ⁇ ️ ⁇ 🏼 ⁇ 🏼 ⁇ 🇪 ⁇ 🏼 ⁇ ♀️ ⁇ 🏼 ⁇ 🏼 ⁇ ♂️ ⁇ 🏼
-  ⁇ 4 real speed levels: Standard, Fast (one effort lower + tool reminders), Super Fast (lowest effort + tools restricted to write/web_search/web_fetch), Ultra (group discussion)
-  ⁇ Since v1.10 Ultra enforces group discussion: Lead assigns roles → members answer in parallel → current model synthesizes; member views stay in collapsible reasoning
-  ⁇ ️ ⁇ ️ ⁇ 🏻 ⁇ ️ ⁇ 🏼 ⁇ ️ ⁇ 🇪 ⁇ 🇪 ⁇ 🏼 ⁇ 🏼 ⁇ 🇪 ⁇ ⁇ 🇪 ⁇ 💪 ⁇ 🇪 ⁇ 🔥 ⁇ 🇪 ⁇ 

## Fakahingoa ʻo e Faʻahinga

 ⁇ Install `dsh-think-speed` from the DSH plugin panel or `dsh plugin --profile desktop add dsh-think-speed`.
 ⁇ ️ Open a reasoning-capable model menu to see the slider and speed row; configure Ultra size/precision under sidebar More → Group Discussion.
 ⁇ The free inference lane needs local Bun on Windows (`~/.bun/bin/bun.exe`), without restarting DSH.

## Requirements

 ⁇ DeepSeek Harness desktop and a model supporting reasoning efforts; local Bun optional for free member lane.

## Fakahinohino

-  ⁇ Speed selection doesn't send OpenAI service_tier (the DSH adapter has no such field); Super Fast restricts tools, so switch back for file reads or shell commands.
-  ⁇ Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## Laiseni mo e ngaahi totongi

 ⁇ LICENSE); upstream Microqian2th/dsh-codex-effort-slider is MIT.

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

