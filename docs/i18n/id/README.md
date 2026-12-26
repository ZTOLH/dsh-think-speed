[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kendali Reasoning & Kecepatan untuk DSH

Kendali kedalaman berpikir dan kecepatan bergaya ChatGPT yang tertanam langsung di pemilih model DeepSeek Harness. Diadaptasi dari Microqian2th/dsh-codex-effort-slider (MIT) dengan mempertahankan slider reasoning dan jembatan DOM, serta menambahkan tingkat kecepatan yang benar-benar mengubah permintaan dan diskusi kelompok Ultra.

## Fitur Utama

- Slider reasoning mencerminkan jumlah reasoning.efforts dan defaultEffort dari menu resmi; tidak menyuntikkan apa pun bila model tanpa reasoning (fail-open)
- Empat tingkat kecepatan nyata: Standard, Fast (satu effort lebih rendah + pengingat alat), Super Fast (effort terendah + alat dibatasi write/web_search/web_fetch), Ultra (diskusi kelompok)
- Sejak v1.10 Ultra mewajibkan diskusi kelompok: Lead membagi peran → anggota menjawab paralel → model saat ini menyintesis; tampilan anggota tersimpan di reasoning yang dapat dilipat
- Effort dasar mencegah eskalasi bertahap; menggeser slider manual mengembalikan kecepatan ke Standard; anggota gagal diganti dan dilacak cooldown, dengan fallback ke aliran resmi

## Mulai Cepat

Pasang `dsh-think-speed` dari panel plugin DSH atau jalankan `dsh plugin --profile desktop add dsh-think-speed`.
Buka menu model yang mendukung reasoning untuk melihat slider dan baris kecepatan; atur ukuran/presisi Ultra di bilah samping More → Group Discussion.
Jalur inferensi gratis memerlukan Bun lokal di Windows (`~/.bun/bin/bun.exe`), tanpa me-restart DSH.

## Persyaratan Sistem

DeepSeek Harness desktop dan model yang mendukung reasoning efforts; Bun lokal opsional untuk jalur anggota gratis.

## Catatan

- Pilihan kecepatan tidak mengirim OpenAI service_tier (adapter DSH tidak memiliki kolom tersebut); Super Fast membatasi alat, jadi beralih kembali untuk membaca berkas atau perintah shell.
- Diadaptasi dari Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); hulu Microqian2th/dsh-codex-effort-slider MIT.

---

Untuk detail lengkap, tangkapan layar dan catatan teknis, lihat [Dokumentasi lengkap bahasa Mandarin](../../../README.md)

