[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Controls de raonament i velocitat per a DSH

Controls de velocitat i profunditat de pensament a l'estil ChatGPT integrats directament al selector de models DeepSeek Harness. Adaptat de Microqian2th/dsh-codex-effort-slider (MIT), mantenint el control lliscant de raonament i el pont DOM alhora que afegeix nivells de velocitat que canvien realment les sol·licituds i la discussió en grup Ultra.

## Característiques

- El control lliscant de raonament reflecteix el raonament del menú oficial. Compte d'esforços i esforç per defecte; sense injecció quan el model no té raonament (fail-open)
- Quatre nivells de velocitat real: Estàndard, Ràpid (un esforç més baix + recordatoris d'eines), Super ràpid (esforç mínim + eines restringides a write/web_search/web_fetch), Ultra (debat en grup)
- Des de la v1.10 Ultra imposa la discussió en grup: el líder assigna rols → els membres responen en paral·lel → el model actual sintetitza; Les opinions dels membres es mantenen en un raonament plegable
- L'esforç inicial evita el trinquet; L'arrossegament manual del control lliscant restableix la velocitat a Estàndard; Els membres fallits se substitueixen i es fan un seguiment del temps de reutilització, amb un retorn al flux oficial

## Un començament ràpid

Instal·leu `dsh-think-speed` des del tauler de connectors DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Obriu un menú de model amb capacitat de raonament per veure el control lliscant i la fila de velocitat; configurar Ultra size/precision a la barra lateral Més → Grup de discussió.
El carril d'inferència lliure necessita Bun local a Windows (`~/.bun/bin/bun.exe`), sense reiniciar DSH.

## Requisits

L'escriptori DeepSeek Harness i un model que recolza els esforços de raonament; Bun local opcional per al carril de membres gratuït.

## Notes

- La selecció de velocitat no envia OpenAI service_tier (l'adaptador DSH no té aquest camp); Super Fast restringeix les eines, així que torneu a llegir fitxers o ordres de shell.
- Adaptat de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider aigües amunt és MIT.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

