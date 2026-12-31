[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrolli i afatës së përfshirjes dhe shpejtësisë për DSH

Kontrolli i shpejtsisë dhe afatës së përfshirjes në stil ChatGPT, i integruar direkte në zgjedhjen e modelit të DeepSeek Harness. Adaptuar nga Microqian2th/dsh-codex-effort-slider (MIT), duke mbështetur sliderin e afatës së përfshirjes dhe bridge-in DOM, duke shtuar nivela shpejtësie që ndryshojnë realisht pyetjet plus grupin e diskutimit të Ultrap.

## Karakteristikat

- Slideri i afatës së përfshirjes mirëpërshtet numrin e afatës së përfshirjes nga menyja oficiale dhe vlera defaultEffort; nuk aplikohet injektimi kur modeli nuk mbahet afatës (kthehesh i mëdhenj)
- Quatro nivela reale të shpejtësisë: Standard, Shpejt (në një nivel më i ulët + thjeshtime të veprave), Super Shpejt (nivel i ulët + veprimet e rrezikuar të limitohen tek shkruar/web_search/web_fetch), Ultra (diskutimi grupi)
- nga v1.10, Ultra forcon diskutimin e grupit: Kryezi zëvendëson rolët → mbështetësit përgjithmonë përgjegjen në paralel → modeli aktual synetizon; vizatimet e mbështetësit që kanë të dhëna janë në formën e kollapsues së afatës së përfshirjes
- Niveli i bazë i afatës së përfshirjes rritje; dragu i shkruar i sliderit rikthehet tek Standard; mbështetësit që më shumë janë zëvendësuar dhe janë trazuar me kohë, me përshtatje në fluturimin oficiale

## Filloni shpejt

Instalo `dsh-think-speed` nga paneli i pluginit të DSH ose `dsh plugin --profile desktop add dsh-think-speed`.
Hyni një menyë e modelit me kapacitet të rrethimit për të shihur skalerin dhe rreshtin e shpejtsisë; konfiguro ni Ultrap në "Më shumë" → "Grupi i Diskutimit".
Rruga e inferencës së lirë nevojitet Bun lokal në Windows (`~/.bun/bin/bun.exe`), pa rikthim të DSH.

## Kërkesat

DeepSeek Harness desktop dhe një model që mbështet rrethimin; Bun lokal është opcional për rrjen e mbështetjes së lirë.

## Notat

- Seleksioni i shpejtsisë nuk transmeton nivelin e serbisit të OpenAI (adapteri i DSH nuk ka këtë fushë); Super Fast mësohet nga veprimet, prandaj shkëndrohuni për leximin e skedarëve apo komandat e shell-it.
- Përdorur nga Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); versioni i lëndës Microqian2th/dsh-codex-effort-slider është MIT.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

