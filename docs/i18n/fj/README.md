[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

Na vakasama titobu kei na vakatotolotaki ni ivakarau ni ChatGPT e vakacurumi vakadodonu ki na DeepSeek Harness model picker. A tauri mai Microqian2th/dsh-codex-effort-slider (MIT), maroroya tiko na kena slaideri ni vakasama kei na DOM bridge ka vakuria na ivakatagedegede ni totolo ka veisautaka dina na kerekere plus na veitalanoa ni ilawalawa Ultra.

## iTuvatuva

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open) Na idusidusi ni vakasama e vakatakarakarataka na vakasama ni menu vakadonui.
- E va na ivakatagedegede ni totolo dina: Standard, Fast (dua na sasaga lailai + ivakananumi ni iyaya), Super Fast (na sasaga lailai duadua + iyaya e yalani me volai/web_search/web_fetch), Ultra (iwasewase ni veivosaki)
- Me tekivu mai na v1.10 Ultra e vakaukauwataka na veivosaki ni ilawalawa: Liutaka na itavi → veitokani ena veitarataravi na isau ni lewenilotu → synthesizes na ivakaraitaki ni gauna oqo; na nodra rai na lewenilotu tiko ga ena vakasama collapsible
- Na sasaga ni baseline e tarova na ratcheting; sausaumi ni drain manual resets vakatotolo ki ivakatagedegede; sa vakaisosomitaki na ilawalawa sega ni cakacaka ka vakamuria na cooldown, vata kei na fallback ki na drodrolagi vakadonui

## Tekivu totolo

Vakacuruma na `dsh-think-speed` mai na DSH plugin panel se `dsh plugin --profile desktop add dsh-think-speed`.
Dolava e dua na ituvatuva ni ivakaraitaki ni vakasama-rawa me ra raica kina na slider kei na iyatu totolo; configure Ultra size/precision under sidebar More → Group Discussion.
Na gaunisala ni inference galala e gadrevi kina na Bun ena katubaleka (`~/.bun/bin/bun.exe`), ka sega ni tekivu tale na DSH.

## Na ka e gadrevi

DeepSeek Harness desktop and a model supporting reasoning efforts; na Bun ni vanua e sega ni gadrevi me baleta na ilakolako galala.

## iVakamacala

- Na digidigi ni totolo e sega ni vakauta na OpenAI service_tier (na adapter ni DSH e sega ni dua na vanua vakaoqo); Super vakatotolo restricts iyaya ni cakacaka, me veisau lesu tale ki na wiliki ni faile se shell ivakaro.
- Yavutaki mai na Microqian2th/dsh-codex-effort-slider (MIT).

## Laivani & iTaukei

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider e MIT.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

