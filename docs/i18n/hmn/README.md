[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kev xav thiab kev tswj ceev rau DSH

ChatGPT-style kev xav txog qhov tob thiab ceev tswj hwm tau muab tso rau hauv DeepSeek Harness model picker. Adapted los ntawm Microqian2th / dsh-codex-effort-slider (MIT), khaws nws lub slider thiab DOM bridge thaum ntxiv cov qib nrawm uas hloov cov lus thov plus Ultra group discussion.

## Cov yam ntxwv

- Reasoning slider mirrors lub official menu's reasoning.efforts count thiab defaultEffort; tsis muaj kev txhaj tshuaj thaum tus qauv tsis muaj qhov xav tau (fail-open)
- Peb qhov ceev tiag: Standard, Faj (ib qho kev ua kom tsawg dua + cov cuab yeej nco qab), Super Fast (ntawm qis tshaj plaws kev ua + cov khoom siv txwv rau sau / web_search / web _fetch), Ultra (kev sib tham pab pawg)
- Vim tias v1.10 Ultra ua kom muaj kev sib tham hauv pab pawg: Lead muab cov haujlwm → Cov neeg siv khoom teb rov qab → Tam sim no lub qauv synthesizes; Tus tswv cuab pom nyob rau hauv collapsible reasoning
- Baseline kev ua kom tsis txhob ratcheting; manual slider drag reset speed to Standard; failed members are substituted and cooldown-tracked, with fallback to the official stream

## Ntxiv mus

Install `dsh-think-speed` los ntawm DSH plugin panel or `dsh plugin --profile desktop add dsh-think-speed`.
Xaiv ib lub tswv yim uas muaj peev xwm los saib cov slider thiab ceev; configure Ultra size/precision under sidebar More → Group Discussion.
Qhov dawb inference lane xav tau local Bun on Windows (`~/.bun/bin/bun.exe`), tsis tas yuav reboot DSH.

## Cov kev xav tau

DeepSeek Harness desktop thiab ib qho qauv txhawb kev xav; local Bun optional rau cov neeg siv dawb.

## Nqe

- Speed xaiv tsis xa OpenAI service_tier (DSH adapter muaj no field); Super ceev txwv cov cuab yeej, ces hloov rov qab rau file reads los yog shell commands.
- Txhim kho los ntawm Microqian2th/dsh-codex-effort-slider (MIT).

## Daim ntawv tso cai & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider yog MIT.

---

Rau ntau yam ntxiv, screenshots thiab tag nrho cov ntaub ntawv, saib [Full Simplified Chinese README](../../../README.md)

