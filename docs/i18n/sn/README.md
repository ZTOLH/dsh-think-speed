[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-kufunga-nokukurumidza ⁇ Kufungisisa & Speed Controls nokuda DSH

ChatGPT-style kufunga kudzika uye kumhanya kudzora zvakanyatsobatanidzwa muDeepSeek Harness modhi picker. Yakashandurwa kubva kuMicroqian2th / dsh-codex-kuedza-slider (MIT), ichichengeta yayo yekufunga slider uye DOM bridge ichiwedzera nhanho dzemhanyi dzinonyatsochinja zvikumbiro pamwe neUltra boka hurukuro.

## Zvinhu

- Slide yekutaura inoratidza pfungwa yehurongwa hwepamutemo.kuedza kunoverengwa uye defaultKushingaira; hapana jekiseni kana muenzaniso usina kufunga (hauna kuvhura)
- Nhanho ina dzechokwadi dzokukurumidza: Standard, Fast (imwe kushanda nesimba shoma + zviyeuchidzo zveshanduro), Super Fast (kuedza kushoma + zvishandiso zvinogumira pakunyora / web_search/web_fetch), Ultra (kukurukurirana kweboka)
- Sezvo v1.10 Ultra rinomanikidza boka hurukuro: Lead anopa mabasa → nhengo kupindura zvakafanana → kuitika womuenzaniso synthesizes; nhengo maonero anoramba ari collapsible kufunga
- Basa rekutanga rinodzivisa ratcheting; ruoko rwekufambisa rutsva runodzokorora kumhanya kune Standard; nhengo dzakatadza dzinotsiviwa uye kudzikira-kunoteverwa, nekudzokera kuhurongwa hwepamutemo

## Kutanga Nokukurumidza

Isa `dsh-think-speed` kubva DSH plugin Panel kana `dsh plugin --profile desktop add dsh-think-speed`.
Vhura menyu yemhando inokwanisa kufunga kuti uone iyo slider uye mutsara wekumhanyisa; gadzirisa Ultra saizi / kunyatsoita pasi pemubhawa wemativi More → Kukurukura kweboka.
The vakasununguka inference lane inoda Local Bun musi Windows (`~/.bun/bin/bun.exe`), pasina restarting DSH.

## Zvinodikanwa

DeepSeek Harness desktop uye muenzaniso kutsigira kufunga nesimba; Local Bun optioneel kuti akasununguka nhengo lane.

## Mashoko

- Kusarudzwa kwekumhanyisa hakutumire OpenAI service_tier (iyo DSH adapter haina munda wakadaro); Super Fast inoderedza maturusi, saka shandura kumashure kuti uverenge mafaera kana mirairo ye shell.
- Yakashandurwa kubva Microqian2th/dsh-codex-effort-slider (MIT).

## Zviremera & Credits

[MIT](../../../LICENSE); upstream Microqian2th / dsh-codex-kuedza-slide ndiye MIT.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

