[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Rezonman & vitès kontwòl pou DSH

ChatGPT-style panse pwofondè ak vitès kontwòl entegre dirèkteman nan DeepSeek Harness modèl picker. Adapte soti nan Microqian2th / dash-codex-effort-slider (MIT), kenbe glisad rezònman li yo ak pon DOM pandan y ap ajoute nivo vitès ki reyèlman chanje demann plis diskisyon gwoup Ultra.

## Karakteristik

- Rezon ki fè glisè reflete rezon ofisyèl meni an.efforts konte ak defaultEffort; pa gen piki lè modèl la manke rezon (pa-louvri)
- Kat nivo vitès reyèl: Standard, Fast (yon efò pi ba + rapèl zouti), Super Fast (pi ba efò + zouti limite a ekri / web_search / web_fetch), Ultra (diskisyon gwoup)
- Depi v1.10 Ultra enpoze diskisyon gwoup: plon asiyen wòl → manm reponn an paralèl → aktyèl modèl sentèz; opinyon manm rete nan rezònman collapsible
- Baseline efò anpeche ratcheting; glisman glise manyèl trennen vitès nan estanda; manm echwe yo ranplase ak refwadisman-swiv, ak fallback nan kouran ofisyèl la

## Kòmanse rapid

Enstale `dsh-think-speed` soti nan panèl la DSH Plugin oswa `dsh plugin --profile desktop add dsh-think-speed`.
Louvri yon meni modèl rezònman-kapab yo wè glisè a ak vitès ranje; configured Ultra gwosè / presizyon anba sidebar Plis → Gwoup diskisyon.
gratis inference chemen bezwen lokal Bun sou Windows (`~/.bun/bin/bun.exe`), san yo pa rdemare DSH.

## Rechèch

DeepSeek Harness Desktop ak yon modèl sipòte efò rezònman; lokal Bun opsyonèl pou liy manm gratis.

## Nòt

- Seleksyon vitès pa voye OpenAI service_tier (adaptè DSH a pa gen okenn jaden sa yo); Super Fast restriksyon zouti, se konsa chanje tounen pou dosye li oswa kòmandman koki.
- Adapte soti nan Microqian2th/dsh-codex-effort-slider (MIT).

## Lisans & Kredi

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider se MIT.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

