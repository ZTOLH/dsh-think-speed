[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls kanggo DSH

Kontrol kacepetan lan ambane mikir gaya ChatGPT sing dibangun langsung ing picker model DeepSeek Harness. Diadaptasikake saka Microqian2th / dsh-codex-effort-slider (MIT), njaga slider penalaran lan jembatan DOM nalika nambah level kacepetan sing sejatine ngowahi panjaluk ditambah diskusi klompok Ultra.

## Fitur

- Slide alesan nggambarake alasan menu resmi.effort count lan defaultEffort; ora injeksi nalika model ora duwe alesan (ngilangi mbukak)
- Papat tingkat kacepetan nyata: Standar, Cepet (siji gaweyan kurang + pangeling alat), Super Cepet (efek paling sithik + alat sing diwatesi kanggo nulis / web_search/web_fetch), Ultra (diskusi klompok)
- Wiwit v1.10 Ultra ngetrapake diskusi klompok: Lead menehi peran → anggota mangsuli kanthi paralel → model saiki disintesis; views anggota tetep ing alesan collapsible
- Efisiensi garis dhasar nyegah ratcheting; drag slider manual ngreset kacepetan kanggo Standard; anggota gagal diganti lan cooldown-tracked, karo fallback menyang stream resmi

## Wiwit cepet

Instal `dsh-think-speed` saka panel plugin DSH utawa `dsh plugin --profile desktop add dsh-think-speed`.
Bukak menu model sing bisa alesan kanggo ndeleng gulung lan baris kacepetan; konfigurasi Ukuran / Precision Ultra ing sidebar More → Diskusi Grup.
Jalur inferensi gratis mbutuhake Bun lokal ing Windows (`~/.bun/bin/bun.exe`), tanpa miwiti maneh DSH.

## Syarat

DeepSeek Harness desktop lan model sing ndhukung upaya penalaran; Bun lokal opsional kanggo jalur anggota gratis.

## Cathetan

- Pilihan kacepetan ora ngirim layanan OpenAI_tier (adapter DSH ora duwe lapangan kasebut); Super Fast matesi alat, mula ganti maneh kanggo maca file utawa perintah shell.
- Diadaptasi saka Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); Upstream Microqian2th / dsh-codex-effort-slider iku MIT.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

