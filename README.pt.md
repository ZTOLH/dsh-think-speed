[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); o projeto original Microqian2th/dsh-codex-effort-slider é MIT.

---

Para detalhes completos, capturas de tela e notas técnicas, consulte [Documentação completa em chinês](README.md)
