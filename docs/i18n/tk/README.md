[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - DSH üçin pikir we tizlik dolandyryşlary

“ChatSPek” stilindäki pikirleniş çuňlugy we tizlik dolandyryşlary gönüden-göni “DeepSeek Harness” modelini saýlaýjyda ýerleşdirildi. Microqian2th / dsh-codex-effort-slider (MIT) -den uýgunlaşdyryldy, pikirleniş slaýderini we DOM köprüsini saklap, islegleri we Ultra topar ara alyp maslahatlaşmasyny hakykatdanam üýtgedýän tizlik derejelerini goşýar.

## Öňki aýratynlyklar

- Slaýderiň sebäbini resmi menýunyň pikirlenişini görkezýär.efforts sanamak we defaultEffort; modelde pikirlenme ýok bolsa sanjym ýok (şowsuz)
- Dört hakyky tizlik derejesi: Standart, Çalt (bir synanyşyk pes + gural ýatlatmalary), Super Çalt (iň pes tagalla + ýazmak / web_search / web_fetch bilen çäklendirilen gurallar), Ultra (topar çekişmesi)
- V1.10 Ultra toparlaýyn ara alyp maslahatlaşmagy ýerine ýetirýänligi sebäpli: Gurşun rollary belleýär → agzalar paralel jogap berýärler → häzirki model sintez edýär; agzalaryň pikirleri çöküp bilýän pikirlerde galýar
- Esasy tagallalar çişirilmeginiň öňüni alýar; el bilen slaýder süýräp tizligi Standard-a täzeden düzýär; şowsuz agzalar resmi akymyna gaýdyp, çalşylýar we yzarlanýar

## Tizden başlamak

`dsh-think-speed`-ni DSH plugin panelinden ýa-da `dsh plugin --profile desktop add dsh-think-speed` guruň.
Slaýderi we tizlik hataryny görmek üçin pikirlenmäge ukyply model menýusyny açyň; Ultra ululygyny / gapdal paneliniň aşagynda takyklygy Has köp → Topar ara alyp maslahatlaşmagy.
Mugt gözleg zolagy, DSH-ni täzeden açmazdan, Windows-da ýerli Bun (`~/.bun/bin/bun.exe`) gerek.

## Çykgytlar

“DeepSeek Harness” iş stoly we pikirleniş tagallalaryny goldaýan model; Mugt agzalar üçin ýerli Bun islege bagly.

## Ýapyklamalar

- Tizligi saýlamak OpenAI service_tier ibermeýär (DSH adapterinde beýle meýdan ýok); “Super Fast” gurallary çäklendirýär, şonuň üçin faýl okamak ýa-da gabyk buýruklary üçin yza gaýdyň.
- Microqian2th / dsh-codex-effort-slider (MIT) -den alyndy.

## Lisans we kreditler

[MIT] (LICENSE); ýokarky akym Microqian2th / dsh-codex-effort-slider MIT.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

