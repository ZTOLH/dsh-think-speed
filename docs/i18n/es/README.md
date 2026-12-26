[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · **Español** · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — profundidad y velocidad de razonamiento para DSH

Controles de «profundidad + velocidad» al estilo ChatGPT directamente en el selector de modelos de DeepSeek Harness. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT): conserva el deslizador y el puente DOM, y añade niveles de velocidad que sí afectan a la petición más el debate grupal Ultra.

## Funciones principales

- El deslizador replica exactamente reasoning.efforts y defaultEffort del menú oficial; no se inyecta si el modelo no razona (fail-open)
- Cuatro niveles reales: Estándar, Rápido (un nivel menos + avisos de herramientas), Súper rápido (mínimo + solo write/web_search/web_fetch), Ultra (debate grupal)
- Desde v1.10 Ultra impone el debate: Lead reparte tareas → miembros responden en paralelo → el modelo actual sintetiza; las opiniones quedan en el razonamiento plegable
- Nivel base evita el descenso acumulativo; arrastrar a mano vuelve a Estándar; sustitución y enfriamiento de miembros fallidos y retorno al flujo oficial

## Inicio rápido

Instala `dsh-think-speed` desde el panel de plugins de DSH o con `dsh plugin --profile desktop add dsh-think-speed`.
Abre el menú de un modelo con razonamiento para ver el deslizador y la fila de velocidad; configura Ultra en barra lateral → Más → Debate grupal.
El carril gratuito requiere Bun local en Windows (`~/.bun/bin/bun.exe`), sin reiniciar DSH.

## Requisitos

DeepSeek Harness escritorio y un modelo con niveles de razonamiento; Bun local opcional para el carril gratuito.

## Notas

- La velocidad no envía OpenAI service_tier (el adaptador de DSH no tiene ese campo); Súper rápido recorta herramientas, vuelve a Estándar/Rápido para leer archivos o ejecutar comandos.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencia y créditos

[MIT](../../../LICENSE); el proyecto original Microqian2th/dsh-codex-effort-slider es MIT.

---

Para detalles completos, capturas y notas técnicas, consulte [Documentación completa en chino](../../../README.md)
