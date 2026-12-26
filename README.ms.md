[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · **Bahasa Melayu** · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider ialah MIT.

---

Untuk butiran lengkap, tangkapan skrin dan nota teknikal, lihat [Dokumentasi penuh bahasa Cina](README.md)

