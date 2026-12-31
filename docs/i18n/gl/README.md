[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls para DSH

Os controis de profundidade e velocidade de pensamento estilo ChatGPT incorporados directamente no selector de modelos DeepSeek Harness. Adaptado do Microqian2th/dsh-codex-effort-slider (MIT), mantendo o seu deslizador de razoamento e ponte DOM mentres engade niveis de velocidade que realmente cambian as solicitudes máis a discusión en grupo Ultra.

## Características

- O control deslizante de razonamento reflicte o raciocinio do menú oficial. os esforzos contan e son por defecto Effort; sen inxección cando o modelo carece de razonamiento (fail-open)
- Catro niveis de velocidade real: Standard, Fast (un esforzo máis baixo + recordatorios da ferramenta), Super Fast (menor esforzo + ferramentas restrinxidas a escribir/web_search/web_fetch), Ultra (discusión en grupo)
- Desde a v1.10 Ultra impón a discusión en grupo: o líder asigna roles → os membros responden en paralelo → o modelo actual sintetiza; as opinións dos membros permanecen no razoamento plegable
- O esforzo de liña de base evita a rotulación; o deslizador manual restablece a velocidade ao estándar; os membros defectuosos son substituídos e seguidos por arrefriamento, con fallback á corrente oficial

## Comezo rápido

Instalar `dsh-think-speed` desde o panel de complementos DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Abrir un menú de modelos con capacidade de razoamento para ver o control deslizante e a fila de velocidade; configurar Tamaño/precisión Ultra na barra lateral Máis → Discusión en grupo.
O carril de inferencia libre require Bun local en Windows (`~/.bun/bin/bun.exe`), sen reiniciar DSH.

## Requisitos

DeepSeek Harness de escritorio e un modelo que apoia os esforzos de razoamento; Bun local opcional para membros libres.

## Notas

- A selección de velocidade non envía OpenAI service_tier (o adaptador DSH non ten tal campo); Super Fast restrinxe as ferramentas, polo que volva a cambiar para ler ficheiros ou comandos de shell.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); arriba Microqian2th/dsh-codex-effort-slider é MIT.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

