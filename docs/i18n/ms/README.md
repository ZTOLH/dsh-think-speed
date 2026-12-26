[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kawalan Penalaran dan Kelajuan untuk DSH

Kawalan kedalaman pemikiran dan kelajuan gaya ChatGPT, tertanam terus dalam pemilih model DeepSeek Harness. Diadaptasi daripada Microqian2th/dsh-codex-effort-slider (MIT) dengan mengekalkan pelaras penalaran dan jambatan DOM, ditambah tahap kelajuan yang benar-benar mengubah permintaan serta perbincangan kumpulan Ultra.

## Ciri Utama

- Pelaras penalaran mencerminkan bilangan reasoning.efforts dan defaultEffort daripada menu rasmi; tiada suntikan jika model tiada penalaran (fail-open)
- Empat tahap kelajuan sebenar: Standard, Fast (satu tahap lebih rendah + peringatan alat), Super Fast (tahap terendah + alat terhad kepada write/web_search/web_fetch), Ultra (perbincangan kumpulan)
- Sejak v1.10 Ultra melaksanakan perbincangan kumpulan: Lead membahagikan peranan → ahli menjawab serentak → model semasa merumuskan; paparan ahli kekal dalam penalaran boleh lipat
- Tahap asas menghalang peningkatan berperingkat; seretan manual menetapkan semula kelajuan ke Standard; ahli yang gagal digantikan dengan rekod cooldown dan sandaran ke aliran rasmi

## Mula Pantas

Pasang `dsh-think-speed` daripada panel pemalam DSH atau `dsh plugin --profile desktop add dsh-think-speed`.
Buka menu model yang menyokong penalaran untuk melihat pelaras dan baris kelajuan; tetapkan saiz/ketepatan Ultra di panel sisi Lain → Perbincangan Kumpulan.
Laluan inferens percuma memerlukan Bun setempat pada Windows (`~/.bun/bin/bun.exe`), tanpa memulakan semula DSH.

## Keperluan Sistem

DeepSeek Harness Desktop dan model yang menyokong usaha penalaran; Bun setempat pilihan untuk laluan ahli percuma.

## Nota

- Pemilihan kelajuan tidak menghantar OpenAI service_tier (penyesuai DSH tiada medan ini); Super Fast mengehad alat, jadi tukar semula untuk membaca fail atau arahan shell.
- Diadaptasi daripada Microqian2th/dsh-codex-effort-slider (MIT).

## Lesen & Penghargaan

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ialah MIT.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](../../../README.md)

