[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Razaun no Kontrolu Velosidade ba DSH

ChatGPT-estilu pensamentu profundidade no kontrolu velocidade iha direita iha DeepSeek Harness modelu picker. Adaptadu husi Microqian2th/dsh-codex-effort-slider (MIT), mantein nia razaun slider no DOM ponte bainhira adiciona níveis de velocidade ne'ebé realmente muda pedidu plus Ultra grupu diskusaun.

## Karakterístika

- Slider razaun reflete kontajen esforsu no esforsu defaultEffort hosi menu ofizial reasoning.efforts; la iha injesaun bainhira modelu laiha razaun (fail-open)
- Nível haat husi velosidade real: Estándar, Rápida (esfuzu ida ki’ik liu + lembran ba ferramenta), Super Rápida(esfusu ki’ak liu + ferramenta limitadu atu hakerek/buska_web/hakerik_web), Ultra (diskusaun grupu)
- Desde v1.10 Ultra aplika diskusaun grupu: Lidera atribui rolu → membru sira hatán paralelamente → modelu atual sintetiza; pozisaun membrus iha razaun collapsible
- Esfuzu bazeline evita ratcheting; arrasta slider manual reseta velosidade ba Padrão; membrus ne'ebé la konsege substitui no cooldown-trace, ho fali ba stream ofisál

## Inísiu Rápidu

Instala `dsh-think-speed` husi panel plugin DSH ka `dsh plugin --profile desktop add dsh-think-speed`.
Hahú menu modelu ho abilidade razaun atu haree slider no fila-leet; konfigura Ultra size/precision iha barra lateral More → Group Discussion.
Linha inférensia livre presiza Bun lokál iha Windows (`~/.bun/bin/bun.exe`), la'ós reinisia DSH.

## Requirements

DeepSeek Harness desktop no modelu ida suporta esforsu razaun; Bun lokal opsionál ba membru livre.

## Nota

- Selesaun velosidade la haruka OpenAI service_tier (adaptador DSH la iha área hanesan); Super-Fasil restrinje ferramenta, nune'e muda fila fali ba leitura filár ka komando shell.
- Adaptadu husi Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensiamentu & Kreditu

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider mak MIT.

---

Para hetan de'it detalhes, screenshots no documentasaun kompletu, hare [Full Simplified Chinese README](../../../README.md)

