[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Razonamiento yéetel controles velocidad utia'al DSH

ChatGPT-estilo pensamiento profundidad yéetel velocidad controles integrados directamente en el selector de modelos DeepSeek Harness.Adaptado desde Microqian2th/dsh-codex-effort-slider (MIT), manteniendo su razonamiento slider y DOM bridge mientras agrega niveles velocidad que realmente cambian solicitudes más discusión grupo Ultra.

## Características

- Le deslizador razonamiento refleja le cuenta u esfuerzos yéetel defaultEffort ti' le menú oficial; no injection cuando el modelo carece de razonamento (fail-open)
- Cuatro niveles velocidad real: estándar, rápido (uno esfuerzo inferior + recordatorios herramienta), Super Fast (menor esfuerzo + herramientas restringidas a escribir / web_search / web _fetch), Ultra (discusión grupo)
- Le versión 1.10 Ultra ku ts'áabal le discusión ti' grupo: Lead asigna roles → miembros responden en paralelo → el modelo actual se sintetiza; vistas u miembro permanecen en razonamiento plegable
- Le esfuerzo baseline evita le ratcheting; arrastrar u deslizador manual restablece velocidad a estándar; los miembros fallidos son sustituidos y cooldown-tracked, con fallback al flujo oficial

## Inicio rápido

Instalar `dsh-think-speed` ti' le panel plugin DSH wa `dsh plugin --profile desktop add dsh-think-speed`.
Abra un menú modelo capaz u razonamiento utia'al u ver el control deslizante yéetel le fila velocidad; configure Ultra tamaño/precisión ti' la barra lateral Más → Discusión Grupo.
Le carril inferencia libre necesita Bun local ti' Windows (`~/.bun/bin/bun.exe`), sin reiniciar DSH.

## Requisitos

DeepSeek Arnese le escritorio yéetel un modelo ku apoya u esfuerzos razonamiento; Bun local opcional utia'al a carril libre.

## Notas

- Le selección velocidad ma' envía le service_tier OpenAI (el adaptador DSH no tiene tal campo); Super Rápido restringe herramientas, por lo que cambia de nuevo para leer archivos o comandos shell.
- Adaptado ti' Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia & Créditos

[MIT](../../../LICENSE); le deslizador esfuerzo código fuente Microqian2th/dsh-codex jach MIT.

---

Para u ma'alo'ob detalles, capturas pantalla yéetel documentación completa, consulte le [Chino simplificado completo README](../../../README.md)

