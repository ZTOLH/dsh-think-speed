[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Controles de raciocinio e velocidade para DSH

Controles de profundidade e velocidade de pensamento estilo ChatGPT incorporados directamente no selector de modelo do DeepSeek Harness. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT), mantendo o deslizador de raciocinio e o puente DOM, engadindo niveis de velocidade que realmente modifícan as solicitudes e o grupo de discusión Ultra.

## Características

- O deslizador de raciocinio reflexiona o número de esforzos de raciocinio e o defaultEffort do menú oficial; non se inyecta cando o modelo non ten raciocinio (abertura de fallo).
- Cadea de niveis reais de velocidade: Estándar, Rápido (un esforzo menor + recordacións de ferramentas), Super Rápido (menor esforzo + ferramentas limitadas a escribir/web_search/web_fetch), Ultra (discusión en grupo).
- Desde v1.10 o Ultra forza unha discusión en grupo: o líder asigna roles → os membros responden paralelamente → o modelo actual sintetiza; as vistas dos membros permanecen en raciocinio collapsible.
- O esforzo base prevén o acelerado; un arrastre manual do deslizador resetea a velocidade ao Estándar; os membros que fallan son substituídos e seguen unha traxectoria de espera, con caída ao fluxo oficial.

## Comezo rápido

Instale `dsh-think-speed` no panel de plugins do DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Abre un menú de modelo con capacidade de razonamento para ver o deslizador e a fila de velocidade; configura o tamaño ou precisión Ultra no menú "Máis → Grupo de Discusión".
A vía de inferencia gratuita necesita Bun local en Windows (`~/.bun/bin/bun.exe`), sen reiniciar DSH.

## Requisitos

DeepSeek Harness desktop e un modelo que soporte esforzos de razonamento; Bun local opcional para a vía de miembro gratuito.

## Notas

- A selección de velocidade non envía o service_tier da OpenAI (o adaptador DSH non ten este campo); Super Fast restringe as ferramentas, por iso volvedes para lecturas de ficheiros ou comandos de shell.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licencias e créditos

[MIT](../../../LICENSE); o código fonte original Microqian2th/dsh-codex-effort-slider é MIT.

---

Para máis detalles, capturas de pantalla e documentación completa, consulte o [Completo README en chino simplificado](../../../README.md)

