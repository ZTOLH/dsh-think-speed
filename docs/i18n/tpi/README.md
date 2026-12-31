[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT stilim tingting daunbilo na spid kontrolim em i stap insait long DeepSeek Harness model piker. Em i kisim long Microqian2th/dsh-codex-effort-slider (MIT), holim raisoning slide bilong en na DOM bris taim em i skruim ol spid level we i senisim tru ol askim wantaim Ultra grup toktok.

## Ol samting

- Raunim slider i soim tingting bilong ofisel menu.efforts count na defaultEffort; no gat injection taim model i no gat tingting (fail-open)
- Fopela kain spit: Standard, Fast (wanpela wok i no bikpela tumas + ol tul i save kirapim tingting bilong man long mekim wok), Super Fast (namba wan wok i sot tru + ol tul tasol i ken raitim/web_search/web_fetch), Ultra (wok bung wantaim ol grup)
- Bihain long v1.10 Ultra i kamapim grup toktok: Lida i makim wok → ol memba i bekim tok wantaim → nau model i kamapim; tingting bilong ol memba i stap insait long rot bilong toktok
- Ol man i no inap mekim wok bilong ol long taim ol i go daun, dispela i pasim rot bilong ol long pundaun; man i save yusim slide bilong stretim bek spit bilong en i go long Standard; ol man i no gat gutpela wok ol i save senisim na bihainim rot bilong koldaun, na ol i ken go bek long ples stret

## Kisim Wok hariap

Insaitim `dsh-think-speed` long DSH plugin panel o `dsh plugin --profile desktop add dsh-think-speed`.
Opim wanpela reasoning-capable model menu long lukim slider na speed row; configure Ultra size/precision aninit long sidebar More → Group Discussion.
Dispela free inference lane i nidim local Bun long Windows (`~/.bun/bin/bun.exe`), na no ken statim gen DSH.

## Ol samting ol i mas mekim

DeepSeek Harness desktops na wanpela model i sapotim wok bilong skelim gut ol samting; local Bun optional long free member lane.

## Ol not

- Speed selection i no salim OpenAI service_tier (DSH adapter i no gat kain field); Super Fast i pasim ol tul, olsem na senisim bek long file reads o shell commands.
- Ol i kisim long Microqian2th/dsh-codex-effort-slider (MIT).

## Tok Pisin na Ol Kredit

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider em MIT.

---

Bilong kisim sampela save moa, piksa bilong skrin na olgeta toksave, lukim [Finim olgeta tok bilong Tok Saina i Stap Oltaim](../../../README.md)

