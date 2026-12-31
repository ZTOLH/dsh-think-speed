[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls per DSH

Lo modèl DeepSeek Harness utiliza lo sistèma de contraròtle de velocitat e la prigondor del pensament ChatGPT. Adaptat a partir de Microqian2th/dsh-codex-effort-slider (MIT), mantenent son logicial de raisonnement e DOM bridge, alara qu'apond los nivèls de velocitat que cambian las requèstas en mai de la discussion en grop Ultra.

## Caracteristicas

- Lo corredor de rasonament rebat lo menú oficial. los esfòrces comptan e son predefinits; pas d'injeccion quand lo modèl a pas de rasonament (fail-open)
- Quatre nivèls de velocitat reals: Standard, Fast (un esfòrç mai bas + remembranças d'esplech), Super Fast (esfòrç minim + espleches limitats a escriure/web_search/web_fetch), Ultra (discussion en grop)
- Dempuèi la version 1.10 Ultra impausa una discussion de grop: Lo cap atribuís los ròtles → los membres respondon en parallèl → lo modèl actual sintetizas; las opinions dels membres demòran dins un rasonament collapsible
- L'esfòrç de basa evitan lo ratcheting; la velocitat es restablida a l'estandard per un deslizador manual; los membres falhats son remplaçats e seguits en refregiment, amb una recaudacion al corrent oficial

## Començament rapid

Installar `dsh-think-speed` del panèl de plug-in DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Dobrir un menú de modèl capabla de rasonament per veire lo rodet e la fila de velocitat; configurar Ultra size/precision jos barra laterala Mai → Discussion en grop.
La carrièra d'inferéncia liura necessita lo Bun local sus Windows (`~/.bun/bin/bun.exe`), sens tornar començar DSH.

## Requèstas

DeepSeek Harness de trabalh e un modèl que sosten los esfòrces de rasonament; local Bun opcional per la carrièra dels membres liures.

## Notas

- La seleccion de velocitat envia pas OpenAI service_tier (l'adaptor DSH a pas aquel camp); Super Fast restrenh las aisinas, doncas cambiatz per legir los fichièrs o comandas del shell.
- Adaptat de Microqian2th/dsh-codex-effort-slider (MIT).

## Licéncia e credits

[MIT]{\displaystyle {\\mathcal {MIT} } LICENSE }; en amont Microqian2th/dsh-codex-effort-slider es lo MIT.

---

Per mai de detalhs, caps d'escrans e documentacion complèta, véder lo [Completa README chinesa simplificada](../../../README.md)

