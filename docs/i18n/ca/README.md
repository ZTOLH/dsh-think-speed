[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls per a DSH

Controls de profunditat i velocitat d'interrogatori en l'estil ChatGPT incrustats directament al selector de models DeepSeek Harness. Adaptat a Microqian2th/dsh-codex-effort-slider (MIT), mantenint el seu deslizador de raonament i pont DOM mentre s'afegeixen nivells de velocitat que realment canvien les sol·licituds més la discussió en grup Ultra.

## Característiques

- El control deslizant de raonament reflecteix el raonament del menú oficial. els esforços compten i són predeterminats; no hi ha injecció quan el model manca de raonament (fail-open)
- Quatre nivells de velocitat reals: Standard, Fast (un esforç menys + recordadors d'eines), Super Fast (menys esforç + eines restringides a escriure/web_search/web_fetch), Ultra (discussó en grup)
- Des de la versió 1.10 Ultra imposa discussió en grup: El líder assigna rols → els membres responguen en paral·lel → el model actual sintetiza; les opinions dels membres es mantenen en un raonament col·lapsable
- L'esforç de la línia de base evita el ratcheting; l'arrastre manual del deslizador restableix la velocitat a Standard; els membres fallits són substituïts i seguits per al refredament, amb un retorn al corrent oficial

## Un començament ràpid

Instal·lar `dsh-think-speed` des del panell de plugins DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Obre un menú de models amb capacitat de raonament per veure el deslizador i la fila de velocitat; configureu Ultra size/precision a la barra lateral Més → Discussó en grup.
El carril d'inferència lliure necessita Bun local a Windows (`~/.bun/bin/bun.exe`), sense reiniciar DSH.

## Requisits

DeepSeek Harness i un model que dóna suport als esforços de raonament; local Bun opcional per a membres gratuïts.

## Notes

- La selecció de velocitat no envia OpenAI service_tier (l'adaptador DSH no té aquest camp); Super Fast restringeix les eines, així que canvieu de nou per a la lectura d'arxius o comandaments de shell.
- Adaptat de Microqian2th/dsh-codex-effort-slider (MIT).

## Licència i crèdits

[MIT] ((LICENSE); a la part superior Microqian2th/dsh-codex-effort-slider és MIT.

---

Per més detalls, captures d'escrí i documentació completa, consulteu el [Completa lectura simplificada xinesa](../../../README.md)

