[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Razonamiento & Velocidad Controles para DSH

ChatGPT-style pensamientos profundos y velocidad controles incrustados directamente en el modelo de selección DeepSeek Harness. Adaptado desde Microqian2th/dsh-codex-effort-slider (MIT), manteniendo su razonamiento slider y DOM bridge mientras agrega velocidad niveles que realmente cambian peticiones más discusión del grupo Ultra.

## Características

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Cuatro niveles de velocidad real: Estándar, Rápido (un esfuerzo menor + herramientas recordatorios), Super Rápido(esforzo más bajo + herramienta restringida para escribir/web_search/web _fetch), Ultra (grupo discusión)
- V1.10-t'aqa phaxsinx Ultra 2.35 ukanx jan walt'äwinak utjawayi: Líderax papelanak asusi → miembrosxa sapürukiwa → modelo actualax sintezi; miembronakäwinakax mä arsuriw sarxi
- Esforzo baseline-ax walpunwa mantatäniwa; manual slider arrastrar satirinakx jan walt'äwin purt'atapat lurani Standard-arxa; aka jaqejj wali ch'amachañ munapkäna uka taqiruw sustituyan, cooldown-tracking-anw lurapxi, fallback-ampiw jayp'u oficial-aru

## Inicio Rápido

Instalar `dsh-think-speed` panel de complemento DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Akañy uka modelo-n razonamiento-x apthapiñ yat'ataw mä menú apatäki, ukaw slider ukat velocidad filas uñji; configure Ultra size/precision sub sidebar More → Group Discussion.
Uñt'asiñ laykux necesita Bun local Windows (`~/.bun/bin/bun.exe`), DSH-n reiniciarjamäñatak ch'amchatapxañäni.

## Requerimientos

DeepSeek Harness desktop ukat modelow yanapt'awayi; local Bun wali wakiskiri lana de miembro libre-rjam.

## Nota

- Velocidad aruxañatakix janiw OpenAI service_tier-ar ist'kiti (DSH adaptadorax janiw uka camponak utjquiti); Super Rápido ukaw herramientanaka sart'i, ukatwa walpunwa apsuñ munani archivonak leyendo ukat shell comandos.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia & Créditos

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ukax MIT.

---

Jaqenak jan walt'äwinx, pantallas ukat documentación completat uñjirïta. [Chino simplificado README](../../../README.md)

