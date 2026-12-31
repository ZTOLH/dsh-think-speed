[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

Na ivakarau ni vakasama ni titobu kei na totolo ni ChatGPT e vakacurumi vakadodonu ena DeepSeek Harness model picker. A tauri mai Microqian2th/dsh-codex-effort-slider (MIT), maroroya tiko na kena ivakamacala slaider kei na DOM na wavu ka vakuria na ivakatagedegede ni vakatotolo ka sa veisau dina na kerekere ka ikuri ni veivosaki ni ilawalawa Ultra.

## iTuvatuva

- Na vosa ni veivakaduiduitaki e vakaraitaka na vosa ni menu.efforts count and defaultEffort; sega ni dua na injection kevaka e sega ni tiko na vakasama (fail-open)
- E va na ivakatagedegede ni totolo dina: Standard, Fast (dua na sasaga lailai + ivakananumi iyaya), Super Fast (vakalailai duadua na sasaga + iyaya e yalani ga me volai/web_search/web_fetch), Ultra (iwasewase ni veivosaki)
- Me tekivu mai na v1.10 Ultra vakauqeti na veivosaki ni ilawalawa: Lewa ni itavi → veitokani ena isau ni veitokani → synthesizes ni ivakaraitaki ni gauna oqo; na nodra rai na lewenilotu tiko ga ena vakasama collapsible
- Na sasaga ni baseline e tarova na ratcheting; sausaumi ni toso ni idre livaliva resets vakatotolo ki na ivakatagedegede; sa vakaisosomitaki na veitiki sega ni cakacaka ka vakamuri cooldown, vata kei na fallback ki na drodrolagi vakadonui

## Tekivu totolo

Vakacuruma na `dsh-think-speed` mai na DSH plugin panel se `dsh plugin --profile desktop add dsh-think-speed`.
Dolava e dua na ituvatuva ni ivakaraitaki ni vakasama-ka me ra raica na slider kei na iyaloyalo totolo; vakarautaka na ivakarau ni Ultra/vinaka ena ruku ni tabana More → Talanoa ni ilawalawa.
Na gaunisala ni inference galala e gadrevi kina na Bun ena Windows (`~/.bun/bin/bun.exe`), ka sega ni tekivu tale na DSH.

## Na ka e gadrevi

DeepSeek Harness desktop kei na dua na ivakaraitaki ni veitokoni ni sasaga ni vakasama; Bun vanua e sega ni gadrevi me baleta na galala ni ilawalawa.

## iVakamacala

- Na digidigi ni totolo e sega ni vakauta na OpenAI service_tier (na DSH adapter e sega ni tiko kina na vanua); Super Fast restricts tools, so switch back for file reads or shell commands.
- Yavutaki mai na Microqian2th/dsh-codex-effort-slider (MIT).

## Laivani & iTaukei

[MIT]{LICENSE}); upstream Microqian2th/dsh-codex-effort-slider e MIT.

---

Me ikuri ni ivakamacala, iyaloyalo kei na ivolatukutuku taucoko, raica na [WASE VAKARUA NI VOSA VAKAIVOLATABU](../../../README.md)

