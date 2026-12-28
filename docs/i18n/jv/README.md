[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls kanggo DSH

Kontrol ambane pamikiran lan kacepetan gaya ChatGPT sing dipasang langsung ing pamilih model DeepSeek Harness. Diadaptasi saka Microqian2th / dash-codex-effort-slider (MIT), njaga geser penalaran lan jembatan DOM nalika nambah level kacepetan sing bener-bener ngganti panjaluk plus diskusi klompok Ultra.

## Fitur

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Papat tingkat kacepetan nyata: Standar, Cepet (siji gaweyan luwih murah + pangeling alat), Super Cepet (upaya paling sithik + alat sing diwatesi kanggo nulis / web_search / web_fetch), Ultra (diskusi klompok)
- Wiwit v1.10 Ultra ngetrapake diskusi klompok: Lead menehi peran → anggota nanggapi kanthi paralel → sintesis model saiki; tampilan anggota tetep ing penalaran sing bisa dilipat
- Upaya baseline nyegah ratcheting; geser geser manual ngreset kacepetan menyang Standar; anggota sing gagal diganti lan dilacak kanthi cooldown, kanthi fallback menyang stream resmi

## Wiwit cepet

Instal `dsh-think-speed` saka panel plugin DSH utawa `dsh plugin --profile desktop add dsh-think-speed`.
Bukak menu model kanthi kemampuan penalaran kanggo ndeleng slider lan baris kacepetan; konfigurasi ukuran Ultra / presisi ing sidebar More → Diskusi Grup.
Jalur kesimpulan gratis mbutuhake Bun lokal ing Windows (`~/.bun/bin/bun.exe`), tanpa miwiti maneh DSH.

## Syarat

Desktop DeepSeek Harness lan model sing ndhukung upaya penalaran; Bun lokal opsional kanggo jalur anggota gratis.

## Cathetan

- Pilihan kacepetan ora ngirim OpenAI service_tier (adapter DSH ora duwe lapangan kaya ngono); Super Cepet mbatesi alat, mula ganti maneh kanggo maca file utawa perintah shell.
- Diadaptasi saka Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensi & Kredit

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider yaiku MIT.

---

Kanggo rincian liyane, gambar layar lan dokumentasi lengkap, deleng [README Cina sing Diprasajahi Lengkap](../../../README.md)

