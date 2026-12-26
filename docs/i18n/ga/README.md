[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Réasúnaíocht & Rialacha luas do DSH

Tá rialaithe domh agus luas smaointeoireachta sa stíl ChatGPT suite go díreach sa roghnaitheoir tsamhail DeepSeek Harness.

## Features

- Tá an t-slider réasúnaithe ag léiriú réasúnú na dtáirgí oifigiúla.
- Ceithre leibhéal luas fíor: Caighdeánach, Ceart (iarracht níos lú amháin + cuimhneachain uirlisí), Super Fast (iarrachtaí is ísle + uirlisí a theorannú le scríobh/search_web_fetch), Ultra (conspraíocht grúpa)
- Ó v1.10 Ultra fhorfheidhmithe plé grúpa: Lead a leithdháileadh ról → comhaltaí freagraí i gcomhthráth → reatha samhail synthesizes; comhlachtaí comhaltaí fanacht i réasúnaíocht collable
- Ní chuireann an iarracht bunaidh cosc ar ratchetting; athshuiteann luas drag slider lámhaigh go Standard; cuirtear na baill neamhbhreathnaithe in ionad agus leanann siad ar ais, le titim ar an sruth oifigiúil

## Tosaíocht Ceart

Cuir `dsh-think-speed` ar bun ón painéal breiseán DSH nó `dsh plugin --profile desktop add dsh-think-speed`.
Oscail roghchlár samhlacha atá in ann réasún a dhéanamh chun an slider agus an sreang luas a fheiceáil; comhtháthú Ultra méid / cruinneas faoi barra taobh Níos mó → Cainte grúpa.
Ní mór don bholán deimhniú saor in aisce Bun áitiúil ar Windows (`~/.bun/bin/bun.exe`), gan DSH a athghníomhú.

## Requirements

DeepSeek Harness deasc agus samhail a thacaíonn le iarrachtaí réasúnaithe; Bun áitiúil roghnach do chliain chomhalta saor in aisce.

## Nótaí

- Ní chuirfidh rogha luas service_tier OpenAI (ní bhfuil réimse den sórt sin ag an oiriúnú DSH); cuireann Super Fast srianta ar uirlisí, mar sin déan aistriú siar chun léitheoireacht comhaid nó ordú shell.
- Athsheoltar ó Microqian2th/dsh-codex-effort-slider (MIT).

## Ceadúnas & Creidtí

[MIT](../../../LICENSE); suas le brabhsáil Microqian2th / dsh-codex-fort-slider tá MIT.

---

Le haghaidh tuilleadh sonraí, grianghraifí scáileán agus doiciméadú iomlán, féach an [Cluiche Aistriúcháin Shínis Simplified README](../../../README.md)

