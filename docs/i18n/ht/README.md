[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-pensasyon vitès ⁇ Rezonman & Kontwòl Vitès pou DSH

ChatGPT-style panse gwo twou san fon ak vitès kontwòl enkòpore dirèkteman nan chofè a DeepSeek Harness modèl. Adapte soti nan Microqian2th / dsh-codex-effort-slider (MIT), kenbe li rezònman slider ak pon DOM pandan y ap ajoute nivo vitès ki reyèlman chanje demann plis Ultra diskisyon gwoup.

## Karakteristik

- Reasoning slider reflete rezònman an nan meni an ofisyèl.effort konte ak defaultEffort; pa gen piki lè modèl la manke rezon (pa louvri)
- Kat nivo vitès reyèl: Estanda, Vit (yon efò ki pi ba + zouti rapèl), Super Fast (pi ba efò + zouti limite a ekri / web_search/web_fetch), Ultra (diskisyon gwoup)
- Depi v1.10 Ultra fòse diskisyon gwoup: Lid atribye wòl → manm reponn an paralèl → modèl aktyèl sentèz; opinyon manm rete nan rezonman kolab
- Efò baz anpeche ratcheting; manyèl glise trennen vitès rèzèt nan Standard; manm echwe yo ranplase ak refwadisman-trace, ak tonbe tounen nan koule ofisyèl la

## Kòmanse rapid

Enstale `dsh-think-speed` nan panèl la DSH Plugin oswa `dsh plugin --profile desktop add dsh-think-speed`.
Louvri yon modèl rezon ki kapab meni pou wè gliseur la ak vitès ranje; konfigirasyon Ultra gwosè / presizyon anba bar bò Plis → Diskisyon Gwoup.
Lan lan lib dediksyon bezwen Bun lokal sou Windows (`~/.bun/bin/bun.exe`), san yo pa rekòmanse DSH.

## Rechèch

DeepSeek Harness Desktop ak yon modèl ki sipòte efò rezònman; lokal Bun opsyonèl pou lan manm gratis.

## Nòt

- Seleksyon vitès pa voye OpenAI service_tier (adaptè DSH a pa gen yon jaden konsa); Super Fast restriksyon zouti, se konsa chanje tounen pou lekti dosye oswa kòmandman Shell.
- Adapte soti nan Microqian2th / dsh-codex-effort-slider (MIT).

## Lisans & Kredi

[MIT](../../../LICENSE); pi wo a Microqian2th / dsh-codex-effort-slider se MIT.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

