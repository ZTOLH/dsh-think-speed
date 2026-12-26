[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Controlul raționamentului și vitezei pentru DSH

Controlul profunzimii gândirii și al vitezei în stil ChatGPT, încorporat direct în selectorul de modele DeepSeek Harness. Adaptat din Microqian2th/dsh-codex-effort-slider (MIT), păstrând glisorul de raționament și puntea DOM, cu niveluri de viteză care modifică efectiv cererile și discuție de grup Ultra.

## Funcții principale

- Glisorul de raționament reflectă numărul reasoning.efforts și defaultEffort din meniul oficial; fără injecție când modelul nu raționează (fail-open)
- Patru niveluri reale de viteză: Standard, Fast (un nivel mai jos + reminder-uri de instrumente), Super Fast (cel mai mic nivel + instrumente limitate la write/web_search/web_fetch), Ultra (discuție de grup)
- Începând cu v1.10 Ultra impune discuția de grup: Lead atribuie roluri → membrii răspund în paralel → modelul curent sintetizează; vizualizările membrilor rămân în raționamentul pliabil
- Nivelul de bază previne escaladarea; tragerea manuală resetează viteza la Standard; membrii eșuați sunt înlocuiți cu urmărire cooldown și rezervă la fluxul oficial

## Pornire rapidă

Instalează `dsh-think-speed` din panoul de pluginuri DSH sau `dsh plugin --profile desktop add dsh-think-speed`.
Deschide meniul unui model cu suport de raționament pentru a vedea glisorul și rândul de viteză; configurează dimensiunea/precizia Ultra în bara laterală Mai mult → Discuție de grup.
Calea de inferență gratuită necesită Bun local pe Windows (`~/.bun/bin/bun.exe`), fără repornirea DSH.

## Cerințe de sistem

DeepSeek Harness Desktop și un model care suportă eforturi de raționament; Bun local opțional pentru calea gratuită a membrilor.

## Note

- Selecția vitezei nu trimite OpenAI service_tier (adaptatorul DSH nu are acest câmp); Super Fast restricționează instrumentele, deci revino înapoi pentru citirea fișierelor sau comenzi shell.
- Adaptat din Microqian2th/dsh-codex-effort-slider (MIT).

## Licență și credite

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider este MIT.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](../../../README.md)

