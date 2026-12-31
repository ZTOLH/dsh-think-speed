[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Rasonament e contraròtles de velocitat per DSH

Los contraròtles de prigondor e de velocitat de pensada d'estil ChatGPT encastrats dirèctament dins lo selector de modèl DeepSeek Harness. Adaptat de Microqian2th/dsh-codex-effort-slider (MIT), en gardant son cursor de rasonament e son pont DOM del temps qu'apond de nivèls de velocitat que cambian vertadièrament las demandas mai la discussion de grop Ultra.

## Caracteristicas

- Lo cursor de rasonament rebat lo rasonament del menut oficial.compte d'esfòrces e esfòrç per defaut; pas d'injeccion quand lo modèl manca de rasonament (fail-open)
- Quatre nivèls de velocitat realas: Estandard, Rapid (un esfòrç mai bas + rapèls d'aisinas), Super Rapid (esfòrç mai bas + aisinas restrenchas a escriure/recèrca_web/observacion_web), Ultra (discussion de grop)
- Dempuèi que v1.10 Ultra fa valer la discussion de grop: Lo cap assigna de ròtles → los membres respondon en parallèl → lo modèl actual sintetiza; las vistas dels membres demòran dins un rasonament plegable
- L'esfòrç de basa empacha lo trinquet; l'arrossegament del cursor manual reïnicializa la velocitat a Estandard; los membres fracassats son substituits e seguits pel refregiment, amb un retorn al flux oficial

## Començament rapid

Installatz `dsh-think-speed` dempuèi lo panèl d'ensambladors DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Dobrir un menut de modèl capable de rasonament per veire lo cursor e la linha de velocitat; configurar la talha/precision ultra jos la barra laterala Mai → Discussion de grop.
La via d'inferéncia liura a besonh de Bun local sus Windows (`~/.bun/bin/bun.exe`), sens reaviar DSH.

## Requèstas

burèu DeepSeek Harness e un modèl que sosten los esfòrces de rasonament; local Bun opcional per via de sòci gratuit.

## Notas

- La seleccion de velocitat manda pas OpenAI service_tier (l'adaptador DSH a pas cap de camp aital); Super Fast restrinh las aisinas, doncas tornatz per las lecturas de fichièrs o las comandas de shell.
- Adaptat de Microqian2th/dsh-codex-effort-slider (MIT).

## Licéncia e credits

[MIT](../../../LICENSE); amont Microqian2th/dsh-codex-effort-slider es MIT.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

