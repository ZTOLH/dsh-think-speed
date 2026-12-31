[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Controls de raonament i velocitat per a DSH

Controls de profunditat i velocitat de pensament en estil ChatGPT integrats directament al selector de model del DeepSeek Harness. Adaptat de Microqian2th/dsh-codex-effort-slider (MIT), manté el seu controlador de raonament i el pont DOM, afegeix nivells de velocitat que realment canven les sol·licituds més un grup de discusió Ultra.

## Característiques

- El controlador de raonament reflecteix el nombre de comptes de raonament.efforts i defaultEffort del menú oficial; no s'injecta quan el model no té raonament (funcionament per defecte).
- Quatre nivells reals de velocitat: Estàndard, Ràpid (un nivell d'esforç més baix + recordatoris de eines), Molt ràpid (esforç més baix + eines limitades a escriure/web_search/web_fetch), Ultra (discusió en grup).
- Des de la versió v1.10, l'Ultra obliga a una discusió en grup: el lider assigna roles → els membres responden en paral·lel → el model actual sintetitza; les vises dels membres es mantenen dins del raonament collapsible.
- L'esforç de base impedeix el ratcheting; un desplaçament manual del controlador resetea la velocitat a Estàndard; els membres que fallin són substituïts i es segueixen amb un sistema de refresc, amb una opció de tornar al flux oficial.

## Un començament ràpid

Instal·leu `dsh-think-speed` des del panel de plugins de DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Obre un menú de model amb capacitat de raonament per veure el deslitzador i la fila de velocitat; configura la mida o precisió Ultra a través de "Més → Grup de discussió" al costat.
La línia d'inferència gratuïta necessita Bun local en Windows (`~/.bun/bin/bun.exe`), sense reiniciar DSH.

## Requisits

DeepSeek Harness per a desktop i un model que suporti esforços de raonament; Bun local opcional per a la línia gratuïta del membre.

## Notes

- La selecció de velocitat no envia el service_tier d'OpenAI (l'adaptador DSH no té aquest camp); Super Fast restringeix les eines, per tant, canvia per llegir fitxers o executar ordres de shell.
- Adaptat de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); l'origen Microqian2th/dsh-codex-effort-slider és MIT.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

