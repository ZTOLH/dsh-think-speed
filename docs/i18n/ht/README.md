[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Rezònman ak kontwòl vitès pou DSH

Kontwòl pwofondè ak vitès panse ak stil ChatGPT entegre dirèkteman nan seleksyon modèl DeepSeek Harness. Adapte de Microqian2th/dsh-codex-effort-slider (MIT), kenbe koulisman rezònman li yo ak pon DOM pandan y ap ajoute nivo vitès ki vrèman chanje demann plis diskisyon gwoup Ultra.

## Karakteristik

- Rezònman kurseur reflete rezònman meni ofisyèl la. Efò konte ak defaultEffort; pa gen piki lè modèl la manke rezònman (fail-louvri)
- Kat nivo vitès reyèl: Creole, Vit (yon efò pi ba + rapèl zouti), Super Rapid (efò ki pi ba + zouti ki gen restriksyon sou ekri/web_search/web_fetch), Ultra (diskisyon gwoup)
- Depi v1.10 Ultra ranfòse diskisyon an gwoup: Dirijan bay wòl → manm yo reponn an paralèl → modèl aktyèl la fè sentèz; opinyon manm yo rete nan rezònman efondab
- Efò debaz anpeche ratcheting; manyèl gliseur trennen reset vitès nan Creole; manm echwe yo ranplase ak refwadisman-swiv, ak repli nan kouran ofisyèl la

## Kòmanse rapid

Enstale `dsh-think-speed` nan panèl DSH plugin oswa `dsh plugin --profile desktop add dsh-think-speed`.
Louvri yon meni modèl ki kapab rezònman pou wè ranje kurseur ak vitès; konfigirasyon Ultra gwosè/presizyon anba ankadre Plis → Gwoup Diskisyon.
Liy enferans gratis la bezwen Bun lokal sou Windows (`~/.bun/bin/bun.exe`), san rekòmanse DSH.

## Rechèch

Desktop DeepSeek Harness ak yon modèl ki sipòte efò rezònman; lokal Bun opsyonèl pou liy manm gratis.

## Nòt

- Seleksyon vitès pa voye OpenAI service_tier (adaptè DSH a pa gen okenn jaden konsa); Super Fast mete restriksyon sou zouti, kidonk chanje tounen pou lekti dosye oswa kòmandman koki.
- Adapte de Microqian2th/dsh-codex-effort-slider (MIT).

## Lisans & Kredi

[MIT](../../../LICENSE); en Microqian2th/dsh-codex-effort-slider se MIT.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

