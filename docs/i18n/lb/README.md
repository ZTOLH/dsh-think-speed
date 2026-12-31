[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Rechneverschäffnëng & Geschwindegkeitskontroll fir DSH

ChatGPT-stilleg Rechneverschäffnëngs- an Geschwindegkeitskontroll, direkt in der DeepSeek Harness Modellwëll. Aangepasst vun Microqian2th/dsh-codex-effort-slider (MIT), mat der Rechneverschäffnëngs-Slider an DOM Bridge, wärend Geschwindegkeitsniveaus, déi e Wäschter verändern, an Ultra-Gruppendiskussion hinzugefügt ginn.

## Features

- D'Rechneverschäffnëngs-Slider spëlt d'Zähler vun der officiellen Menü "reasoning.efforts" an "defaultEffort"; kee Injektion, wann d'Modell Rechneverschäffnëngen lack (fail-open)
- Vier echte Geschwindegkeitsniveaus: Standard, Schnell (ein Niveau nieder + Werkzeuge-Reminders), Super Schnell (niedrigste Verschäffnëng + Werkzeuge beschränkt op Schreiben/web_search/web_fetch), Ultra (Gruppendiskussion)
- Säit v1.10: Ultra erzëngt Gruppendiskussion: Lead weist Rëll zu → Mitglieder antwéieren parallele → aktuell Modell sinnert; Mitgliedsersehungen bleiwen in der kollapsiblen Rechneverschäffnëng
- Baseline Verschäffnëng verhinderet Ratcheting; manueler Slider-Dräi resetzt Geschwindegkeitsniveau zu Standard; fehlende Mitglieder sinn ersetz, koult-geprüft, mat Fallback an der officiellen Stream

## Schnell Start

Installéiert `dsh-think-speed` vun der DSH Pluginpanel oder `dsh plugin --profile desktop add dsh-think-speed`.
Öffne e Model-Menu mat Rechne-Vermögen, fir d'Gliderei an d'Geschwënnegszeile ze sehe; kënscht Ultra Gréisse/Präzision an der Sidebar "More → Group Discussion".
D'kéier Inferenzstrecke braucht lokal Bun an Windows (`~/.bun/bin/bun.exe`), wéi d'DSH net neie gestart gëtt.

## D'Erfuerderunge

DeepSeek Harness Desktop an e Model wat Rechne-Vermögen supportéiert; lokal Bun ass optional fir d'kéier Mitgliedstrecke.

## Notzen

- D'Geschwënnegsselection sendt kee OpenAI service_tier (d'DSH-Adapter huet d'Field net); Super Fast beschränkt d'Wëssenschaft, d'Wäert fir File-Lesungen oder Shell-Befehle wäert d'Geschwënnegszeile wäert.
- Adaptéiert vun Microqian2th/dsh-codex-effort-slider (MIT).

## Lizenz & Kreditt

[MIT](../../../LICENSE); d'Ursprung vun Microqian2th/dsh-codex-effort-slider ass MIT.

---

Fir méi Detailer, Screenshots an komplett Dokumentatioun kuckt [FULL Vereinfacht chinesesch README](../../../README.md)

