[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls për DSH

Kontrollet e thellësisë dhe shpejtësisë së të menduarit në stilin ChatGPT të ngulitura direkt në zgjedhësin e modelit DeepSeek Harness. Adaptuar nga Microqian2th / dash-codex-effort-slider (MIT), duke mbajtur slider-in e tij të arsyetimit dhe urën DOM ndërsa shton nivelet e shpejtësisë që me të vërtetë ndryshojnë kërkesat plus diskutimin e grupit Ultra.

## Karakteristikat

- Slider i arsyetimit pasqyron arsyetimin e menusë zyrtare.përpjekjet llogariten dhe janë të paracaktuaraEffort; nuk injektohet kur modeli mungon arsyetim (fail-open)
- Katër nivele të shpejtësisë reale: Standard, Fast (një përpjekje më e ulët + kujtesat e mjetit), Super Fast (përpjekja më e vogël + mjetet e kufizuara për të shkruar / web_search / web_fetch), Ultra (diskusi në grup)
- Që nga versioni 1.10 Ultra forcon diskutimin në grup: Udhëheqja cakton rolet → anëtarët përgjigjen paralelisht → modeli i tanishëm sintetizon; pikëpamjet e anëtarëve qëndrojnë në arsyetim të përplasshëm
- Përpjekja bazë parandalon ratcheting; tërheqja manuale e rrëshqitjes rivendos shpejtësinë në Standard; anëtarët e dështuar zëvendësohen dhe ndjekin ftohtjen, me rikthim në rrjedhën zyrtare

## Filloni shpejt

Instalo `dsh-think-speed` nga paneli i shtojcave të DSH ose `dsh plugin --profile desktop add dsh-think-speed`.
Hapni një menu modeli me aftësi arsyetimi për të parë rrëshqitësin dhe rreshtin e shpejtësisë; konfiguroni madhësinë / saktësinë Ultra në shiritin anësor Më shumë → Diskutim i grupit.
Rruga e inferencës së lirë ka nevojë për Bun lokal në Windows (`~/.bun/bin/bun.exe`), pa rifilluar DSH.

## Kërkesat

DeepSeek Harness desktop dhe një model që mbështet përpjekjet e arsyetimit; Bun lokal opsional për rrugën e lirë të anëtarëve.

## Notat

- Zgjedhja e shpejtësisë nuk dërgon OpenAI service_tier (adapteri DSH nuk ka një fushë të tillë); Super Fast kufizon mjetet, kështu që kthehu për leximin e skedarëve ose komandat e shell.
- Përshtatur nga Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider është MIT.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

