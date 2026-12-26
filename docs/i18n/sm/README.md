[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Faʻamatalaga ma le saoasaoa o le puleaina mo DSH

ChatGPT-style loloto mafaufau ma le saoasaoa pulea tuʻufaʻatasia saʻo i le DeepSeek Harness faʻataʻitaʻiga pikiina. fetuunai mai Microqian2th / dsh-codex-effort-slider (MIT), tausia lona finauga slider ma DOM alalaupapa ao faaopoopoina saoasaoa tulaga e moni suia talosaga plus Ultra talanoaga vaega.

## Vaega

- O le slider o le faataitaiga e atagia mai ai le faataitaia o le lisi aloaia.
- Fa tulaga saoasaoa moni: Standard, anapogi (o le tasi taumafaiga itiiti + meafaigaluega faamanatu), Super Fast (sili taumafaiga + meafaigaluega faatapulaaina e tusi / web_search/web_fetch), Ultra (talanoaga vaega)
- Talu mai v1.10 Ultra faamalosia talanoaga vaega: Taitai tofia matafaioi → tagata e tali tutusa → synthesizes faataitaiga i le taimi nei; manatu tagata e tumau i le fesuiaiga o mafuaaga
- Faʻavae taumafaiga taofia ratcheting; tusi lesona toso toso toe setiina saosaoa i Standard; ua suia le toilalo vaega ma cooldown-tracked, ma fallback i le tafe aloaia

## Amata vave

Faʻapipiʻi le `dsh-think-speed` mai le DSH plugin panel poʻo le `dsh plugin --profile desktop add dsh-think-speed`.
Tatala se lisi faataitaiga e mafai ona faʻataʻitaʻia ai le manatu e vaʻai i le slider ma le saoasaoa laina; configure Ultra size/precision under sidebar More → Group Discussion.
O le ala o le fuaina o manatu e manaomia Bun i le lotoifale i Pupuni (`~/.bun/bin/bun.exe`), e aunoa ma le toe amata DSH.

## Manaoga

DeepSeek Harness desktop ma se faataitaiga e lagolagoina taumafaiga o le mafaufau; Bun lotoifale filifiliga mo saoloto ala auai.

## Faʻamatalaga

- O le saoasaoa filifilia e le auina atu OpenAI service_tier (le DSH adapter e leai se fanua); Super Fast faatapulaaina meafaigaluega, o lea fesuiai i tua mo faila faitau poʻo poloaiga shell.
- Faʻatulagaina mai Microqian2th / dsh-codex-effort-slider (MIT).

## Laisene & Faaunetupe

[MIT](../../../LICENSE); Upstream Microqian2th / dsh-codex-malosi-slider o MIT.

---

Mo nisi faamatalaga, screenshots ma pepa aloaia atoa, vaai i le [Faitau atoa o le gagana Saina ua faafaigofieina](../../../README.md)

