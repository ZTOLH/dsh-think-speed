[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-think-speed ⁇ Reasoning & Speed Controls ar gyfer DSH

Mae rheoliadau dyfnder meddwl a chyflymder fel ChatGPT wedi'u gosod yn uniongyrchol yn y dewiswr model DeepSeek Harness.

## Mae'r nodweddion

- Mae'r sgleider rhesymeg yn adlewyrchu rhesymeg y menu swyddogol.Mae ymdrechion yn cael eu cyfrif ac yn ddiffoddEffort; dim mewnsugno pan fydd y model heb rhesymeg (dyd-gynnwyd)
- Pedwar lefel cyflymder go iawn: Standard, Pwys (un ymdrech yn llai + atgofion offer), Super Pwys (ymdrech is+innau wedi'u cyfyngu i ysgrifennu/webb_search/webb-dalu), Ultra (dewission grŵp)
- Gan fod v1.10 Ultra yn gorfodi trafodaeth grŵp: Mae'r arweinydd yn rhoi rolau → mae aelodau'n ateb mewn parallel → mae'r model presennol yn synthesawu; mae golygfeydd aelod yn aros mewn rhesymeg collable
- Mae'r ymdrech sylfaenol yn atal rhaith; mae'r sgleider drawd llaw yn ail-reoli cyflymder i Safon; mae aelodau methu wedi cael eu lleirio ac yn cael eu dilyn ar ôl y gostwng, gyda gwrthdaro i'r ffryng swyddogol

## Dechreuad cyflym

Ynniwyddu `dsh-think-speed` o'r panel plugin DSH neu `dsh plugin --profile desktop add dsh-think-speed`.
Agorwch ddewislen model sy'n gallu rhesymeg i weld y rownd glyswr a chyflymder; gosod Ultra maint/precysiwn o dan bar ochr Mwy → Cyfarfod Gwop.
Mae'r llwybr dedysgu rhydd yn angen Bun lleol ar Windows (`~/.bun/bin/bun.exe`), heb ail-ddyfodi DSH.

## Gofynion

DeepSeek Harness desktop a model sy'n cefnogi ymdrechion rhesymeg; Bun lleol yn ddewisol ar gyfer llinell aelod am ddim.

## Nodynnau

- Nid yw dewis cyflymder yn anfon OpenAI service_tier (Nid oes gan y adapter DSH y maes o'r fath); mae Super Fast yn cyfyngu ar offer, felly newid i ôl ar gyfer darllen ffeil neu orchmynion shell.
- Wedi'i addasu o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); y tu hwnt i'r afon Microqian2th / dsh-codex-effort-slider yw MIT.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

