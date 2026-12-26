[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · **Deutsch** · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Denktiefe & Geschwindigkeit für DSH

ChatGPT-artige Regler für Denktiefe und Geschwindigkeit direkt im Modellauswähler von DeepSeek Harness. Adaptiert von Microqian2th/dsh-codex-effort-slider (MIT): Denkaufwandsregler und DOM-Brücke bleiben, dazu kommen tatsächlich wirksame Geschwindigkeitsstufen und Ultra-Gruppendiskussion.

## Hauptfunktionen

- Der Regler spiegelt exakt reasoning.efforts und defaultEffort des offiziellen Menüs; keine Injektion bei Modellen ohne Denkfunktion (fail-open)
- Vier wirkungsvolle Stufen: Standard, Schnell (eine Stufe tiefer + Werkzeughinweise), Superschnell (niedrigste Stufe + nur write/web_search/web_fetch), Ultra (Gruppendiskussion)
- Seit v1.10 erzwingt Ultra die Diskussion: Lead verteilt Rollen → Mitglieder antworten parallel → aktuelles Modell synthesiert; Ansichten im einklappbaren Denkblock
- Baseline verhindert schleichendes Herunterstufen; manuelles Ziehen setzt auf Standard; Ersatz und Cooldown ausgefallener Mitglieder, Fallback auf offiziellen Stream

## Schnellstart

`dsh-think-speed` über das DSH-Plugin-Panel installieren oder `dsh plugin --profile desktop add dsh-think-speed` ausführen.
Menü eines Modells mit Denkfunktion öffnen: Regler und Geschwindigkeitszeile erscheinen. Ultra-Größe/Präzision unter Seitenleiste → Mehr → Gruppendiskussion.
Der kostenlose Kanal benötigt lokales Bun unter Windows (`~/.bun/bin/bun.exe`), kein DSH-Neustart nötig.

## Systemanforderungen

DeepSeek Harness Desktop mit einem Modell, das Denkaufwandsstufen unterstützt; lokales Bun optional für den freien Kanal.

## Hinweise

- Die Geschwindigkeit sendet kein OpenAI service_tier (fehlt im DSH-Adapter); Superschnell schränkt Werkzeuge ein — für Dateilesen/Befehle auf Standard/Schnell zurückwechseln.
- Adaptiert von Microqian2th/dsh-codex-effort-slider (MIT).

## Lizenz und Nachweise

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider ist MIT.

---

Alle Details, Screenshots und technische Hinweise finden Sie in [Vollständige chinesische Dokumentation](../../../README.md)
