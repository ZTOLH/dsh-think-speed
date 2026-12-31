[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls fir DSH

ChatGPT-Stil Denken Déift a Geschwindegkeet Kontrollen direkt an der DeepSeek Harness Modell Picker agebett. Adaptéiert vu Microqian2th / dash-codex-effort-slider (MIT), hält säin Argumentatiounsslider an DOM Bréck wärend d'Geschwindegkeetsniveauer bäigefüügt ginn déi wierklech Ufroen änneren plus Ultra Gruppediskussioun.

## Features

- Den Argumentatiouns-Slider reflektéiert d'Argumentatioun vum offiziellen Menü.efforts count and defaultEffort; keng Injektioun wann de Modell kee Grond huet (fail-open)
- Véier real Geschwindegkeetsniveauen: Standard, Schnell (eent Effort méi niddereg + Tool Erënnerungen), Super Fast (klengsten Effort + Tools limitéiert fir ze schreiwen / web_search / web_fetch), Ultra (Gruppdiskussioun)
- Zënter v1.10 Ultra fuerdert d'Gruppdiskussioun: Lead weist Rollen → Memberen äntweren parallel → aktuell Modell synthetiséiert; Member Meenungen bleiwen am kollapsiblen Argument
- Baseline Ustrengung verhënnert ratcheting; manuell Schlittschneider Drock Reset Geschwindegkeet op Standard; gescheitert Memberen sinn ersat an cooldown-verfollegt, mat fallback zu der offizieller Stroum

## Schnell Start

Installéiert `dsh-think-speed` vum DSH Plugin Panel oder `dsh plugin --profile desktop add dsh-think-speed`.
Öffnet e Modell-Menü mat der Fäegkeet fir ze denken, fir de Schieber an d'Geschwindegkeetsreih ze gesinn; konfiguréiert Ultra Gréisst / Präzisioun ënnert der Sidebar méi → Grupp Diskussioun.
De gratis Inferenz Lane brauch lokal Bun op Windows (`~/.bun/bin/bun.exe`), ouni DSH nei ze starten.

## D'Erfuerderunge

DeepSeek Harness Desktop an e Modell fir d'Argumentatioun ze ënnerstëtzen; lokal Bun optional fir gratis Member Lane.

## Notzen

- Geschwindegkeetswahl schéckt net OpenAI service_tier (den DSH Adapter huet kee sou Feld); Super Fast beschränkt Tools, also wiesselt zréck fir Datei Liesen oder Shell Kommandoen.
- Adaptéiert vum Microqian2th/dsh-codex-effort-slider (MIT).

## Lizenz & Kreditt

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ass MIT.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

