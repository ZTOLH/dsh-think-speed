[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Plugin de Pensamiento i Velocidad para DSH

Kontrol estilo ChatGPT de «nivel de pensamiento + velocidad» integrado en el selektor de modelos de DSH. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT), konserva el deslizador de razonamiento i agrega niveles de velocidad reales i diskusion de grupo Ultra.

## Karakteristikas

- Deslizador kopia los niveles reasoning.efforts i defaultEffort del menu ofisial; no se inyeksa si no ay razonamiento (fail-open)
- Kuatro niveles reales: Estandar, Rapido, Super Rapido ( herramientas write/web_search/web_fetch ) i Ultra (grupo)
- Ultra desde v1.10 fuerza diskusion de grupo: Lead reparte → miembros responden en paralelo → modelo aktivo sintetiza
- Base anti-trinqueta, arrastre manual vuelve a estandar; miembros fallidos se reponen i ay enfriamiento

## Empieso Rapido

Instalar `dsh-think-speed` en el panel de plugins DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Abrir menu de modelo kon nivel de razonamiento para ver deslizador i niveles; Ultra se konfigura en 「更多 → 小组讨论」.
Karril SUPER FAST requiere Bun lokal (`~/.bun/bin/bun.exe` en Windows, sin reabrir DSH).

## Rekizitos

DeepSeek Harness Desktop i modelo kon nivel de razonamiento; Bun opsional para karril gratuito.

## Notas

- No se envia service_tier de OpenAI; Super Rapido reduce la tabla de herramientas, vuelve a Estandar/Rapido si nesesita leer archivos o komandos.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensia i Rekonosimiento

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider es MIT.

---

Para mas detalyos, imajes i dokumentasion kompleta, mirar el [README Kompleto en Chino Simplifikado](../../../README.md)

