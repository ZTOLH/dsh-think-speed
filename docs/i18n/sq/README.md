[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Arsyetimi dhe kontrollet e shpejtësisë për DSH

Kontrollet e thellësisë dhe shpejtësisë së të menduarit në stilin ChatGPT të ngulitura direkt në përzgjedhësin e modelit DeepSeek Harness. Përshtatur nga Microqian2th/dsh-codex-fort-slider (MIT), duke mbajtur rrëshqitësin e tij të arsyetimit dhe urën DOM duke shtuar nivele shpejtësie që ndryshojnë vërtet kërkesat plus diskutimin në grup Ultra.

## Karakteristikat

- Rrëshqitësi i arsyetimit pasqyron arsyetimin e menysë zyrtare. numërimi i përpjekjeve dhe i parazgjedhur përpjekjet; nuk ka injeksion kur modelit i mungon arsyetimi (fail-open)
- Katër nivele reale të shpejtësisë: standard, i shpejtë (një përpjekje më i ulët + rikujtues mjetesh), Super i shpejtë (përpjekja më e ulët + mjete të kufizuara për të shkruar/kërkim_web/web_fetch), Ultra (diskutim në grup)
- Meqenëse v1.10 Ultra forcon diskutimin në grup: Drejtuesi cakton role → anëtarët përgjigjen paralelisht → modeli aktual sintetizon; pikëpamjet e anëtarëve qëndrojnë në arsyetim të palosshëm
- Përpjekja bazë parandalon rrahjen; zvarritja manuale e rrëshqitësit rivendos shpejtësinë në Standard; anëtarët e dështuar zëvendësohen dhe gjurmohen me qetësi, me rikthim në transmetimin zyrtar

## Filloni shpejt

Instaloni `dsh-think-speed` nga paneli i shtojcave DSH ose `dsh plugin --profile desktop add dsh-think-speed`.
Hapni një meny modeli të aftë për arsyetim për të parë rreshtin e rrëshqitësit dhe shpejtësisë; konfiguroni madhësinë/precisionin Ultra nën shiritin anësor Më shumë → Diskutim në grup.
Korsia e konkluzionit falas ka nevojë për Bun lokale në Windows (`~/.bun/bin/bun.exe`), pa rifilluar DSH.

## Kërkesat

DeepSeek Harness desktop dhe një model që mbështet përpjekjet e arsyetimit; Bun lokale opsionale për korsinë e anëtarëve falas.

## Notat

- Zgjedhja e shpejtësisë nuk dërgon OpenAI service_tier (përshtatësi DSH nuk ka një fushë të tillë); Super Fast kufizon mjetet, kështu që kthehu përsëri për leximin e skedarëve ose komandat e guaskës.
- Përshtatur nga Microqian2th/dsh-codex-fort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); në rrjedhën e sipërme Microqian2th/dsh-codex-fort-slider është MIT.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

