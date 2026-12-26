[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razonament i controls de velocitat per a DSH

Controls de profunditat i velocitat de pensament d'estil ChatGPT incorporats directament en el selector de models DeepSeek Harness. Adaptat des del Microqian2th / dsh-codex-effort-slider (MIT), mantint el seu slider de racionalització i pont DOM mentre s'afegeixen nivells de velocitat que realment canvien les sol·licituds més la discussió grup Ultra.

## Característiques

- El slider de raons reflecteix el raonsament del menú oficial. els esforços contaran i es fa a la prova d'impuls; no hi ha injecció quan el model no té raons (no s'obre)
- Quatre nivells de velocitat reals: Standard, Fast (un esforç inferior + recordatori d'eines), Super Fast (most effort + tools restringit a escriure/web_search/web_fetch), Ultra (discussió en grup)
- Des de la versió 1.10 Ultra enforça el discurs grup: Lead assigna rols → els membres responden en paral·lel → el model actual sintetiza; les opinions dels membres es mantenen en un raonsament collapsible
- L'esforç de la línia de base impedeix el ratcheting; el arrastre manual restabeleix la velocitat a Standard; els membres fallits són substituïts i es refregiten, amb un retorn al flux oficial

## Un començament ràpid

Installa `dsh-think-speed` des del panel de plugins DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Obre un menú de models capaços de racionalització per veure el slider i la fila de velocitat; configureu mida/precisió Ultra sota la barra lateral Més → Discussió en grup.
El cors de inferència lliure necessita Bun local en Windows (`~/.bun/bin/bun.exe`), sense reiniciar DSH.

## Requisits

DeepSeek Harness escritori i un model que dóna suport als esforços de raonsament; local Bun opcional per a la banda dels membres lliure.

## Notes

- La selecció de velocitat no envia OpenAI service_tier (l'adapter DSH no té aquest camp); Super Fast restringeix les eines, així que tornem a canviar per llegir arxius o comandos de shell.
- Adaptat a partir de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT](../../../LICENSE); en alta afluència Microqian2th/dsh-codex-effort-slider és MIT.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

