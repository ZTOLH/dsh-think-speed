[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reasoning & Speed Controls for DSH

ChatGPT-style thinking depth and speed controls wey dey sit directly inside DeepSeek Harness model picker. Dem adapt am from Microqian2th/dsh-codex-effort-slider (MIT), keep di reasoning slider and DOM bridge, and add speed levels wey really change requests plus Ultra group discussion.

## Di Main Thing Dem

- Reasoning slider dey mirror official menu reasoning.efforts count and defaultEffort; no injection when model no get reasoning (fail-open)
- Four real speed levels: Standard, Fast (one effort lower + tool reminders), Super Fast (lowest effort + tools restricted to write/web_search/web_fetch), Ultra (group discussion)
- From v1.10 Ultra dey enforce group discussion: Lead assign roles → members answer parallel → current model synthesize; member views dey stay for collapsible reasoning
- Baseline effort dey prevent ratcheting; manual slider drag dey reset speed to Standard; failed members dey get substituted with cooldown tracking, plus fallback to official stream

## How to Start Am Quick

Install `dsh-think-speed` from DSH plugin panel or run `dsh plugin --profile desktop add dsh-think-speed`.
Open reasoning-capable model menu to see slider and speed row; set Ultra size/precision under sidebar More → Group Discussion.
Free inference lane need local Bun for Windows (`~/.bun/bin/bun.exe`), no need restart DSH.

## Wetin You Need

DeepSeek Harness desktop and model wey support reasoning efforts; local Bun optional for free member lane.

## Take Note

- Speed selection no send OpenAI service_tier (DSH adapter no get such field); Super Fast dey restrict tools, so switch back for file reads or shell commands.
- Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider na MIT.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](../../../README.md)

