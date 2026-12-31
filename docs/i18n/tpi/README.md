[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-stiel tingting daunbilo na spit kontrolim embedded stret long DeepSeek Harness model piker. Adapted from Microqian2th/dsh-codex-effort-slider (MIT), holim tingting bilong em slider na DOM bris taim yu adding spit levels that really change requests plus Ultra grup toktok.

## Ol samting

- Ol tok i stap long dispela slide i soim ol tok bilong menu.efforts count na defaultEffort; no gat inject taim model i no gat tok (fail-open)
- Fopela kain spit: Standard, Fast (wanpela wok i no bikpela tumas + ol tul i save kirapim tingting), Super Fast (lain bilong wok i liklik tru + ol tul em yu inap raitim/web_search/web_fetch tasol), Ultra (wok long grup)
- Long v1.10 Ultra i kamapim grup toktok: Lida i makim wok → ol memba i bekim long wankain taim → nau model i mekim; tingting bilong ol memba i stap insait long rot bilong skelim gut tok
- Ol i no inap mekim wok long rot bilong ol, na ol i save go bek long rot bilong gavman

## Kisim Wok hariap

Instal `dsh-think-speed` long DSH plugin panel o `dsh plugin --profile desktop add dsh-think-speed`.
Opim wanpela model menu we yu inap lukim ol slider na spid row; konfigure Ultra size/precision aninit long sidebar More → Group Discussion.
Dispela fri inferens lain i nidim lokal Bun long Windows (`~/.bun/bin/bun.exe`), na no ken statim gen DSH.

## Ol samting ol i mas mekim

DeepSeek Harness desktops na wanpela model bilong helpim wok bilong skelim gut ol samting; local Bun opsional long free memba lane.

## Ol not

- Speed selection i no salim OpenAI service_tier (DSH adapter i no gat kain field); Super Fast i pasim ol tul, olsem na senisim bek long file reads o shell commands.
- Ol i kisim dispela tok long Microqian2th/dsh-codex-effort-slider (MIT).

## Tok Pisin na Ol Kredit

[MIT]{\displaystyle {MIT}{LICENSE}}); long hap antap Microqian2th/dsh-codex-effort-slider em MIT.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

