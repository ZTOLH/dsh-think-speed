[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# speed-think ⁇ Reasoning & Speed Controls pikeun DSH

ChatGPT gaya pamikiran jero sarta kadali speed embedded langsung dina DeepSeek Harness model picker. diadaptasi ti Microqian2th / dsh-codex-effort-slide (MIT), ngajaga indung alesan na DOM sasak bari nambahkeun laju tingkat nu sabenerna ngarobah requests ditambah Ultra diskusi grup.

## Fitur-fitur

- Sliding alesan ngagambarkeun alesan menu resmi.effort count jeung defaultEffort; euweuh suntik lamun model teu boga alesan (teu kabuka)
- Opat tingkat speed nyata: Standar, Gancang (salah usaha kirang + panginget alat), Super Fast (gancangan panghandapna + alat diwatesan pikeun nulis / web_search/web_fetch), Ultra (diskusi grup)
- Kusabab v1.10 Ultra enforces diskusi grup: Lead assigns peran → anggota ngajawab dina paralel → modél ayeuna sintesis; views anggota tetep di alesan collapsible
- Usaha garis dasar nyegah ratcheting; speed manual geser ngageser deui ka Standar; anggota gagal diganti jeung cooldown-tracked, kalawan balik ka aliran resmi

## Mimiti Gancang

Masang `dsh-think-speed` ti panel plug-in DSH atawa `dsh plugin --profile desktop add dsh-think-speed`.
Buka menu model anu tiasa ngabingungkeun pikeun ningali garis geser sareng kagancangan; ngonpigurasikeun ukuran / akurasi Ultra dina sidebar More → Diskusi Grup.
jalur inferensi bébas perlu Bun lokal dina Windows (`~/.bun/bin/bun.exe`), tanpa restarting DSH.

## Syarat

DeepSeek Harness desktop jeung model ngarojong usaha alesan; lokal Bun opsional pikeun free anggota lane.

## Catetan

- Pilihan laju henteu ngirimkeun service_tier OpenAI (adapter DSH teu ngagaduhan lapangan sapertos kitu); Super Fast ngawatesan alat, janten ngalih deui pikeun maca file atanapi paréntah shell.
- Diadaptasi ti Microqian2th/dsh-codex-effort-slider (MIT).

## Lisénsi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th / dsh-codex-effort-slider nyaéta MIT.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

