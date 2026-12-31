[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

Rialaithe doimhneachta agus luas smaointeoireachta ar stíl ChatGPT atá leabaithe go díreach sa roghnaitheoir samhla DeepSeek Harness. Oiriúnaithe ó Microqian2th/dsh-codex-effort-slider (MIT), ag coinneáil a sleamhnán réasúnaíochta agus droichead DOM agus leibhéil luas á chur leis a athraíonn iarratais i ndáiríre chomh maith le plé Ultra grúpa.

## Features

- Léiríonn sleamhnáin réasúnaithe réasúnaíocht an roghchlár oifigiúil. comhaireamh iarrachtaí agus réamhshocraithe Effort; gan instealladh nuair nach bhfuil réasúnacht ag an tsamhail (fail-open)
- Ceithre leibhéal luas fíor: Caighdeánach, Gasta (iarracht amháin níos ísle + cuimhní cinn uirlisí), Super Fast (iarrachtaí is ísle + uirlisí teoranta le scríobh/web_search/web_fetch), Ultra (ghrúpa díospóireacht)
- Ó v1.10 Ultra cuireann sé plé grúpa i bhfeidhm: Ceannaíonn ceannaire róil → freagraíonn baill san am céanna → déanann samhail reatha sintéis; fanann tuairimí na mball i réasúnaíocht intuigthe
- Cuidíonn an t-iarracht bhunlíne le ratcheting; athshocraíonn sleamhnán sleamhnáin lámhleabhar luas go caighdeánach; cuirtear comhaltaí a d'fhás as áit agus déantar iad a rianú, le fallback chuig an sruth oifigiúil

## Tosaíocht Ceart

Install `dsh-think-speed` ó phainéal breiseán DSH nó `dsh plugin --profile desktop add dsh-think-speed`.
Oscail roghchlár múnla réasúnaithe chun an sleamhnáin agus an tsraith luas a fheiceáil; déan saincheaptha Ultra-mhéid/chruinneas faoi bharr taobhlíne Níos mó → Comhrá Grúpa.
Teastaíonn Bun áitiúil ar Windows (`~/.bun/bin/bun.exe`) ón léine inference saor in aisce, gan DSH a atosú.

## Requirements

DeepSeek Harness deisce agus samhail a thacaíonn le hiarrachtaí réasúnaithe; Bun áitiúil roghnach do shlí ball saor in aisce.

## Nótaí

- Ní seolann roghnú luas OpenAI service_tier (níl réimse den sórt sin ag an oiriúnaí DSH); cuireann Super Fast srianta ar uirlisí, mar sin cas ar ais le haghaidh léitheoireachta comhad nó orduithe craiceann.
- Oiriúnaithe ó Microqian2th/dsh-codex-effort-slider (MIT).

## Ceadúnas & Creidtí

[MIT](../../../LICENSE); is é MIT an Microqian2th/dsh-codex-effort-slider atá thuas staoin.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

