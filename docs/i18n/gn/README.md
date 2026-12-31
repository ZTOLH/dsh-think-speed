[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH (Ñe'ẽñemi ha Tape pya'e ñemboguata)

ChatGPT-style pensamiento ipypuku ha pya'e control oñemoĩva DeepSeek Harness modelo oiporavóva ryepýpe. Ojejapo Microqian2th/dsh-codex-effort-slider (MIT) guive, omombaretevo slide razonamiento ha puente DOM ombojoajúvo nivel de velocidad omoambuéva requisito añetéva ha avei aty ñomongeta Ultra.

## Mba'eporã

- Ñembohovake slider ohechauka mbohovake menu oficial. esfuerzos cuenta ha defaultEffort; no injección pe modelo ndorekóiva razonamiento (fail-open)
- Irundy nivel de velocidad real: Standard, Fast (peteĩ esfuerzo mbovyve + tembiporu mandu'a), Super Fast (ñeha'ã michĩvéva + tembipuru oñemoha'ãnga jehai/web_search/web_fetch), Ultra (discusión en grupo)
- V1.10 guive Ultra omopyendáva ñomongeta atýpe: Mburuvicha omoî tembiaporâ → temimbo'ekuéra ombohovái porâ → ko'áĝa oîva modelo ombojoajúva; temimbo'e remiandu opyta razonamiento collapsible-pe
- Ñepytyvõ ojeipysóva ombotove ñembyai; deslizador manual omboguata jey velocidad estándar-pe; umi miembro ho'a va'ekue oñemoambue ha oñeg̃uahẽ cooldown rapykuéri, ojevy jeyvo corriente oficial-pe

## Oñepyrũ pya'e

Emoĩ `dsh-think-speed` DSH panel plug-in térã `dsh plugin --profile desktop add dsh-think-speed` guive.
Eikutu peteĩ menú modelo-pe ikatúva ojehecha razonamiento reheve ehecha hag̃ua deslizante ha fila de velocidad; emoĩmba Ultra tamaño/precisión barra lateral-pe Más → Discusión grupal.
Pe línea de inferencia libre oikotevẽ Bun local Windows-pe (`~/.bun/bin/bun.exe`), oñepyrû'ỹre DSH.

## Requisitos

DeepSeek Harness escritorio ha peteĩ modelo oipytyvõva razonamiento esfuerzo; local Bun opcional miembro libre-pe g̃uarã.

## Ñemohenda:

- Velocidad jeporavo nomondói OpenAI service_tier (adaptor DSH ndoguerekói upe campo); Super Fast omombyky tembipuru'i, upévare embotyjey elee hag̃ua archivo térã ejehaipyre.
- Ojejapo Microqian2th/dsh-codex-effort-slider (MIT) guive.

## Licencia & Créditos rehegua

[MIT](../../../LICENSE); yvate gotyo Microqian2th/dsh-codex-effort-slider ha'e MIT.

---

Jehechakuaa, jehechauka ha documentación completa rehecha [LEED China Simplified Complete README](../../../README.md)

