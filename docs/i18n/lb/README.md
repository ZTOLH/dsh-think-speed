[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - Begrënnung & Geschwindegkeetskontrolle fir DSH

ChatGPT-Stil Denken Déift a Geschwindegkeet Kontrollen direkt am DeepSeek Harness Modell Picker agebaut. Adaptéiert vum Microqian2th/dsh-codex-effort-slider (MIT), hält seng Begrënnungsschieber an DOM Bréck wärend d'Geschwindegkeetsniveauen bäidroen déi wierklech Ufroe änneren plus Ultra Grupp Diskussioun.

## Features

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; keng Injektioun wann de Modell Begrënnung feelt (fail-open)
- Véier richteg Geschwindegkeetsniveauen: Standard, Schnell (een Effort méi niddereg + Tool Erënnerungen), Super Schnell (niddregsten Effort + Tools limitéiert op Schreiwen/Web_Search/Web_fetch), Ultra (Gruppdiskussioun)
- Zënter v1.10 Ultra erzwéngen Gruppediskussioun: Lead verdeelt Rollen → Memberen äntweren parallel → aktuelle Modell synthetiséiert; Member Meenung bleiwen am zesummeklappbare Begrënnung
- Baseline Effort verhënnert ratcheting; manuelle Schieber Drag setzt d'Geschwindegkeet op Standard zréck; gescheitert Membere ginn ersat a cooldown-verfollegt, mat Réckfall op den offiziellen Stream

## Schnell Start

Installéiert `dsh-think-speed` vum DSH Plugin Panel oder `dsh plugin --profile desktop add dsh-think-speed`.
Öffnen e Begrënnungsfäeg Modellmenü fir de Schieber a Geschwindegkeetsrei ze gesinn; konfiguréieren Ultra Gréisst / Präzisioun ënner Sidebar Méi → Grupp Diskussioun.
Déi gratis Inferenzbunn brauch lokal Bun op Windows (`~/.bun/bin/bun.exe`), ouni DSH nei ze starten.

## D'Erfuerderunge

DeepSeek Harness Desktop an e Modell ënnerstëtzt Begrënnung Efforten; lokal Bun fakultativ fir gratis Member Lane.

## Notzen

- Speed ​​Auswiel schéckt net OpenAI service_tier (den DSH Adapter huet keen esou Feld); Super Fast beschränkt Tools, also schalt zréck fir Dateieliesen oder Shellbefehl.
- Adaptéiert vum Microqian2th / dsh-codex-effort-slider (MIT).

## Lizenz & Kreditt

[MIT](../../../LICENSE); upstream Microqian2th / dsh-codex-effort-slider ass MIT.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

