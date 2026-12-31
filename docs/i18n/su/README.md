[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrol Kecepatan & Berpikir kanggo DSH

Kontrol kedalaman & kecepatan berpikir gaya ChatGPT disisipkan langsung di pilihan model DeepSeek Harness. Diadaptasi dari Microqian2th/dsh-codex-effort-slider (MIT), merta tetapkeun slider berpikir lan jembatan DOM, sarta tambahan tingkat kecepatan yen benar-benar ngubah permintaan plus diskusi kelompok Ultra.

## Fitur-fitur

- Slider berpikir mirip jumlah count reasoning.efforts lan defaultEffort di menu resmi; tanpa injeksi kana model tanpa berpikir (gagal terbuka)
- Empat tingkat kecepatan nyata: Standar, Cepat (satu tingkat kurang dari usaha + pengingat alat), Super Cepat (usaha terendah + alat dibatasi jadi tulis/web_search/web_fetch), Ultra (diskusi kelompok)
- Sejak v1.10 Ultra mewajibkan diskusi kelompok: Pemimpin menetapkan peran → anggota menjawab secara paralel → model saat ini menyintesis; tampilan anggota tetap di kolapsi berpikir
- Usaha dasar mencegah peningkatan otomatis; penggeser manuall menyetel kecepatan kana Standar; anggota gagal disubstitusi lan didaftar cooldown, dengen fallback ke aliran resmi

## Mimiti Gancang

Pasang `dsh-think-speed` tina panel plugin DSH atanapi `dsh plugin --profile desktop add dsh-think-speed`.
Ngebuka menu model kang bisa ngajak pikiran untuksahe slider éta lan baris kecepatan; ngatur ukuran/keakuratan Ultra di sidebar Leuwih → Group Discussion.
Jalur inferensi gratis meneuhi Bun lokal di Windows (`~/.bun/bin/bun.exe`), tanpa mewangun DSH.

## Syarat

DeepSeek Harness desktop lan model kang bisa ngajak pikiran; Bun lokal opsi kanggo jalur anggota gratis.

## Catetan

- Pilihan kecepatan nepi ngirim service_tier OpenAI (adapter DSH tidahe field ieu); Super Fast ngatur tool, jadi balikkeun pikeun baca file atanapi perintah shell.
- Diadaptasi dari Microqian2th/dsh-codex-effort-slider (MIT).

## Lisénsi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ieu MIT.

---

Pikeun leuwih jéntré, screenshots jeung dokuméntasi lengkep, tingali [Bacaan Basa Cina Nu Dibasajankeun](../../../README.md)

