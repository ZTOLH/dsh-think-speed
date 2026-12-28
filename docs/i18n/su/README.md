[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls pikeun DSH

ChatGPT-gaya pamikiran jero jeung kontrol speed embedded langsung dina DeepSeek Harness model picker. diadaptasi ti Microqian2th/dsh-codex-effort-slider (MIT), ngajaga slide reasoning sarta DOM sasak bari nambahkeun tingkat speed nu bener ngarobah requests tambah sawala grup Ultra.

## Fitur-fitur

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Opat tingkat laju nyata: Standar, Gancang (salah usaha handap + alat panginget), Super Fast (usaha panghandapna + pakakas diwatesan pikeun nulis / web_search / web_fetch), Ultra (diskusi grup)
- Kusabab v1.10 Ultra ngalaksanakeun diskusi grup: Kalungguhan nangtukeun kalungguhan → anggota ngajawab sacara paralel → modél ayeuna nyintésis; pamadegan anggota tetep dina alesan anu tiasa dilipat
- Baseline usaha nyegah ratcheting; geser slider manual resets speed ka Standar; anggota gagal anu diganti jeung cooldown-lacak, kalawan fallback ka stream resmi

## Mimiti Gancang

Pasang `dsh-think-speed` tina panel plugin DSH atanapi `dsh plugin --profile desktop add dsh-think-speed`.
Buka menu modél anu sanggup alesan pikeun ningali slider sareng baris kagancangan; ngonpigurasikeun ukuran Ultra / presisi dina sidebar Langkung → Diskusi Grup.
Jalur inferensi bébas merlukeun Bun lokal dina Windows (`~/.bun/bin/bun.exe`), tanpa restarting DSH.

## Syarat

DeepSeek Harness desktop jeung modél ngarojong usaha alesan; Bun lokal opsional pikeun jalur anggota bébas.

## Catetan

- Speed selection teu ngirimkeun OpenAI service_tier (adapter DSH teu boga widang saperti); Super Fast ngawatesan pakakas, jadi pindah deui pikeun maca file atawa paréntah cangkang.
- Diadaptasi tina Microqian2th/dsh-codex-effort-slider (MIT).

## Lisénsi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider nyaéta MIT.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

