[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ÇatGPT stilinde pikirlemegiň çuňlugyny we tizliginiñ gözegçiligi derrew DeepSeek Harness model saýlaýjyna salynýar. Mikroqian2th/dsh-codex-effort-slider (MIT) -den alnan, öz düşündiriş slaýdyny we DOM köprügini saklap, soragy hakykatdan üýtgedýän tizlik derejelerini we Ultra topar gürrüňlerini goşýar.

## Öňki aýratynlyklar

- Reasoning slaýderi resmi menüniň pikirini görkezer.efforts sany we defaultEffort; modelde pikir bolmasa injeksiýa edilmez (fail-open)
- Dört sany hakyky tizlik derejesi: Standart, Tiz (bir tagalla az + gural ýatlatmalary), Hassa Tez (iň az tagalla + gurallar ýazmak/web_search/web_fetch bilen çaklanylýar), Ultra (gurupada pikir alyş)
- Ultranyň 1.10-njy nusgasyndan bäri topara gürleşmegi talap edýär: Öňbaşçylyk etmek rollary belleýär → agzalar bilelikde jogap berýärler → häzirki nusga synteze edilýär; agzasynyň pikirleri birleşdirilip düşündirilip durýar
- Başlygda çakmaklykdan saklanýar; el bilen sürtülýän tizligi Standart derejä gaýtdyrýar; başarnyksyz agzalar çalşyrylýar we sowuklama yzynda tutulýar, resmi çeşmä gaýdyp gelmek

## Tizden başlamak

`dsh-think-speed`'i DSH eklentisi panelinden ýa-da `dsh plugin --profile desktop add dsh-think-speed`'den sazlaň.
Gelip çykýan we tizlik satyryny görmek üçin pikirlenmek bilen baglanyşykly model menüsini aç; Ultra ululygyny/täpligini kenar çubugynda "Daha köp" → Topara gürrüňdeşlik astynda düz.
Azat netije ýolu ýerli Bun di Windows (`~/.bun/bin/bun.exe`) gerekleýär, DSH-i täzeden başlatman.

## Çykgytlar

DeepSeek Harness desktopy we pikirlenmek çalyşýanlary goldaýan bir nusga; ýerli Bun pulsuz üýşürýänler üçin fakultatif.

## Ýapyklamalar

- Çaltlyk saýlamak OpenAI service_tier ibermeýär (DSH adapterinde beýle meýdan ýok); Super Fast gurallary çäklendirir, şonuň üçin faýl okamak ýa-da shell buýruklar üçin yza öwrül.
- Microqian2th/dsh-codex-effort-slider (MIT) tarapyndan kabul edilýär.

## Lisans we kreditler

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

