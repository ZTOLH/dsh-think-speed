[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Pengaturan Penalaran & Kecepatan kanggo DSH

Pengaturan kedalaman lan kecepatan nganggo gaya ChatGPT ditempatake langsung ing pilih model DeepSeek Harness. Diadaptasi saka Microqian2th/dsh-codex-effort-slider (MIT), ngekang pengaturan penalaran lan jembatan DOM, saka kecepatan sing nyata nduweni pengaruh ing permintaan plus diskusi kelompok Ultra.

## Fitur

- Slider penalaran mirip karo jumlah reasoning.efforts lan defaultEffort saka menu resmi; ana penghentian injeksi kala model ngganti penalaran (gagal terbuka)
- Empat tingkat kecepatan nyata: Standar, Cepat (satu tingkat kurang ing pengalaman + peringatan alat), Super Cepat (pengalaman paling rendah + alat dibatasi kanggo nulis/web_search/web_fetch), Ultra (diskusi kelompok)
- Mulai saka v1.10, Ultra mewajibake diskusi kelompok: Lead nembak peran → anggota jawab paralel → model saiki nyambung; tampilan anggota tetap ing penalaran sing bisa dikurangi
- Pengaturan dasar mencegah peningkatan otomatis; penggunaan slider manual ngembalikan kecepatan menyang Standar; anggota gagal disubstitusi lan dicatat karo pending, kanthi fallback kanggo aliran resmi

## Wiwit cepet

Pasang `dsh-think-speed` saka panel plugin DSH aja `dsh plugin --profile desktop add dsh-think-speed`.
Membuka menu model kanggo nganggo kapasitas ngendiwa, ngeklik slider lan baris kecepatan; ngatur ukuran/keakuratan Ultra dina sidebar "More → Group Discussion".
Jalur inferensi gratis kudu nganggo Bun lokal ing Windows (`~/.bun/bin/bun.exe`), tanpa menehi DSH.

## Syarat

DeepSeek Harness desktop lan model sing menehi kegiatan ngendiwa; Bun lokal bisa dipakai kanggo jalur anggota gratis.

## Cathetan

- Pilihan kecepatan ora ngeklik layanan OpenAI service_tier (adapter DSH ora punika field iki); Super Fast mbatasi alat, jadi kembalikan kanggo ngganti file utawa perintah shell.
- Diadaptasi dari Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); sumber Microqian2th/dsh-codex-effort-slider yaiku MIT.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

