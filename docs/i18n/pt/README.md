[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · **Português** · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — profundidade e velocidade de raciocínio no DSH

Controles de «profundidade + velocidade» estilo ChatGPT diretamente no seletor de modelos do DeepSeek Harness. Adaptado de Microqian2th/dsh-codex-effort-slider (MIT): mantém o controle e a ponte DOM e adiciona níveis de velocidade que realmente afetam a requisição, além do debate em grupo Ultra.

## Recursos principais

- O controle replica exatamente reasoning.efforts e defaultEffort do menu oficial; não é injetado se o modelo não raciocina (fail-open)
- Quatro níveis reais: Padrão, Rápido (um nível abaixo + avisos de ferramentas), Super rápido (mínimo + apenas write/web_search/web_fetch), Ultra (debate em grupo)
- Desde a v1.10, Ultra impõe o debate: Lead divide tarefas → membros respondem em paralelo → modelo atual sintetiza; opiniões ficam no bloco recolhível
- Nível base evita degradação progressiva; arrastar manualmente volta a Padrão; substituição e cooldown de membros com falha e fallback ao fluxo oficial

## Início rápido

Instale `dsh-think-speed` pelo painel de plugins do DSH ou `dsh plugin --profile desktop add dsh-think-speed`.
Abra o menu de um modelo com raciocínio para ver o controle e a linha de velocidade; ajuste Ultra em barra lateral → Mais → Debate em grupo.
A via gratuita precisa de Bun local no Windows (`~/.bun/bin/bun.exe`), sem reiniciar o DSH.

## Requisitos

DeepSeek Harness Desktop com modelo que suporte níveis de raciocínio; Bun local opcional para a via gratuita.

## Observações

- A velocidade não envia OpenAI service_tier (campo ausente no adaptador DSH); Super rápido restringe ferramentas — volte a Padrão/Rápido para ler arquivos ou rodar comandos.
- Adaptado de Microqian2th/dsh-codex-effort-slider (MIT).

## Licença e créditos

[MIT](../../../LICENSE); o projeto original Microqian2th/dsh-codex-effort-slider é MIT.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](../../../README.md)
