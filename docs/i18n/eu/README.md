[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSHren "reasoning" eta "speed" kontrolak

ChatGPT-estilako "thinking depth" eta "speed" kontrolak, DeepSeek Harness modeloaren aukeratze menuan egiten dira. Microqian2th/dsh-codex-effort-slider (MIT) bidez sortua da, "reasoning slider" eta DOM bridge mantentzen du, baina "speed levels" gehiago gehitzen ditu, eta "Ultra group discussion" ere.

## Berezitasunak

- "Reasoning slider" erabiltzailearen menurako "reasoning.efforts" edo "defaultEffort" balioa egiten du; modeloa ez du "reasoning" ondo egingo baldin bada (fail-open).
- Zerrendan zehaztutako lau "speed level": Standard, Fast (erabiltzailearen "effort" bat gutxiago + tool reminder), Super Fast (gutxienez "effort" + toolak ez dute esku egiten, web_search/web_fetch), Ultra (group discussion).
- v1.10 batean, Ultra "group discussion" egiten du: Lead zerbait erabiltzailea sortu → besteak paralelak erantzun → modeloa sinergia egiten du; erabiltzaileen ikuspenak ez dira zehaztutako "reasoning" bidez.
- Baseline effort ez du ratcheting-ekin; manualeko sliderren zatia "Standard" balioa aldatzen du; huts dagoen erabiltzaileak aldatu eta "cooldown" aztertuta, ordezkatuz "official stream" bidez.

## Azkar hasi

DSH plugin panela edo `dsh plugin --profile desktop add dsh-think-speed` bidez `dsh-think-speed` instalatu.
Zerbitzua egiten duen modeloa erabili, zuzenean zehaztutako slider eta azalpena ikusteko; Ultra tamaina/ingurumena konfiguratu sidebarren "Hautatu" → "Gertaera Zerbitzua" bidez.
Liburua egiten duen zerbitzua Windowsetan Bun lokalak behar du (`~/.bun/bin/bun.exe`), DSH ezin da bereziki aldatu.

## Beharrezkoak

DeepSeek Harness desktop eta modeloa egiten duen azalpena; liburua egiteko zerbaita, Bun lokalak behar ez dago.

## Oharrak

- Herrerik ez duen OpenAI service_tier (DSH adaptatzaileak hau ez daukazu); Super Fast eskuak zehaztuta dago, hauen ondoren fitxategiak edo shell komandoak erabili behar ditu.
- Microqian2th/dsh-codex-effort-slider (MIT) deskonposatua da.

## Lizentzia eta kredituak

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider ezberdina MIT da.

---

Informazio gehiago, pantaila-irudiak eta dokumentazio osoa [Txinatar Hizkuntza Sinplifikatuaren Irakurketa](../../../README.md)

