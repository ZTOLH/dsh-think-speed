[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Controis de razoamento e velocidade para DSH

Controis de velocidade e profundidade de pensamento ao estilo ChatGPT integrados directamente no selector de modelos DeepSeek Harness. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT), mantendo o control deslizante de razoamento e a ponte DOM ao tempo que engade niveis de velocidade que realmente cambian as solicitudes e a discusión en grupo Ultra.

## Características

- O control deslizante de razoamento reflicte o razoamento do menú oficial. Conta esforzos e Esforzo por defecto; sen inxección cando o modelo carece de razoamento (fail-open)
- Catro niveis de velocidade real: Estándar, Rápido (un esforzo máis baixo + recordatorios de ferramentas), Super Rápido (esforzo máis baixo + ferramentas restrinxidas a write/web_search/web_fetch), Ultra (discusión en grupo)
- Desde a versión 1.10 Ultra aplica a discusión en grupo: o líder asigna roles → os membros responden en paralelo → o modelo actual sintetiza; As opinións dos membros permanecen nun razoamento colapsable
- O esforzo de base evita o trinquete; O arrastre manual do control deslizante restablece a velocidade a Estándar; Os membros que fallan son substituídos e son un seguimento do enfriamento, con reposición ao fluxo oficial

## Comezo rápido

Instala `dsh-think-speed` desde o panel de complementos DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Abre un menú de modelo capaz de razoar para ver o control deslizante e a fila de velocidade; configurar Ultra Size/Precision na barra lateral Máis → Discusión en grupo.
O carril de inferencia gratuíto necesita Bun local en Windows (`~/.bun/bin/bun.exe`), sen reiniciar DSH.

## Requisitos

escritorio DeepSeek Harness e un modelo de apoio aos esforzos de razoamento; Bun local opcional para o carril de membros gratuíto.

## Notas

- A selección de velocidade non envía o nivel de servizo OpenAI (o adaptador DSH non ten tal campo); Súper Rápido restrinxe as ferramentas, así que volva a lectura de ficheiros ou comandos de shell.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); ascendente Microqian2th/dsh-codex-effort-slider é MIT.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

