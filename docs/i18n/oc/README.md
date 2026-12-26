[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razonament e Controls de velocitat per DSH

Lo sistèma de control de la prigondor e de la velocitat dins lo estil ChatGPT incorporat dirèctament dins lo picador del modèl DeepSeek Harness. Adaptat a partir del Microqian2th/dsh-codex-effort-slider (MIT), gardant son slider de racionalizacion e ponch DOM en aglutinant los nivèls de velocitat que cambian vertadièrament las demandas e la discussion de grop Ultra.

## Caracteristicas

- Lo slider de racionalizacion reflècta lo racionalizatge del menú oficial.
- Quatre nivèls de velocitat reals: Standard, Fast (un effort mai bas + remembranças d'instrument), Super Fast (lo mejan effort + instruments limitats a escriure/web_search/web_fetch), Ultra (discussion en grop)
- Dempuèi la version 1.10 Ultra força la discussion de grop: Lead assegura de ròtles → membres respondon en paralelh → lo modèl actual sintetizèt; las vistas dels membres demòran dins un racionalizacion collapsible
- L'esforç de basa impede la ratcheting; lo draguer manual desvolopa la velocitat a Standard; los membres falhats son substituits e se seguisson per refrescar, amb un retrach al flux oficial

## Començament rapid

Installar `dsh-think-speed` del panèl de plug-in DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Ouvre un menú de modèl capable de racionalizacion per veire lo slider e la linha de velocitat; configurar la talha/precision Ultra dins la barra laterala Mai → Discussion en grop.
Lo cors de inferéncia libera necessita Bun local sus Windows (`~/.bun/bin/bun.exe`), sens reiniciar DSH.

## Requèstas

DeepSeek Harness desktop e un modèl que sosten los esfòrces de racionalizacion; local Bun opcional per la corsia dels membres gratuits.

## Notas

- La seleccion de velocitat envia pas OpenAI service_tier (l'adaptor DSH a pas d'aquel camp); Super Fast restringís los metòdes, doncas tornatz cambiar per las lecturas de fichièrs o comandas de shell.
- Adaptat a partir de Microqian2th/dsh-codex-effort-slider (MIT).

## Licéncia e credits

[MIT](../../../LICENSE); en amont del Microqian2th/dsh-codex-effort-slider es MIT.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

