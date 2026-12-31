[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-think-speed ⁇ Razoñamento e control de velocidade para DSH

Control de profundidade e velocidade no estilo ChatGPT incorporados directamente na selector de modelos DeepSeek Harness. Adaptado a partir do Microqian2th / dsh-codex-effort-slider (MIT), mantendo o seu deslizador de razonamento e ponte DOM ao mesmo tempo que engade niveis de velocidade que realmente cambian solicitudes máis Ultra discusión en grupo.

## Características

- O deslizador de razonamento reflicte o raciocinio do menú oficial.
- Cuatro niveis reais de velocidade: estándar, rápido (un esforzo menor + recordatorios de ferramentas), súper rápido (o menor esforzo + ferramentas restrinxidas a escribir/web_search/web_fetch), ultra (discusión en grupo)
- Desde que a versión 1.10 Ultra impón o debate de grupo: Lead asigna roles → membros responden en paralelo → o modelo actual síntesis; as opinións dos membros permanecen no razonamento colable
- O esforzo de referencia impide a aceleración; o arrastrador manual restablece a velocidade á norma; os membros fallidos son substituídos e seguen o proceso de refrixeración, coa retroceso ao fluxo oficial

## Comezo rápido

Instala `dsh-think-speed` desde o panel de plugins DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Abre un menú de modelos con capacidade de razonamento para ver o deslizador e a fila de velocidade; configure Ultra tamaño/precisión na barra lateral Máis → Discución en grupo.
O carril de inferencia libre necesita Bun local en Windows (`~/.bun/bin/bun.exe`), sen reiniciar DSH.

## Requisitos

DeepSeek Harness desktop e un modelo que apoia os esforzos de razoamento; local Bun opcional para membro libre.

## Notas

- A selección de velocidade non envía OpenAI service_tier (o adaptador DSH non ten tal campo); Super Fast restrinxe as ferramentas, polo que volve para ler ficheiros ou comandos shell.
- Adaptado a partir de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); río arriba Microqian2th / dsh-codex-effort-slider é MIT.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

