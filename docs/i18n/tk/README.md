[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ DSH üçin pikiri we tizligi kontrol

ChatGPT-syklamly pikir çuňlugy we tizligi kontrolleri DeepSeek Harness modeli saýlap aljagyna bejerilen. Microqian2th / dsh kodeks-ýagtalma-sliderinden (MIT) üýtgedilen, pikiriň sürgünçini we DOM köprüsini saklap, talaplary we Ultra topar gürrüňini has-da özgerden tizligi düzewi goşýar.

## Öňki aýratynlyklar

- Esasy esasy esasy menüde pikirlenmegiň nusgasyny görkezýän pikiri.Sagatlar sanalýar we öňkilikEjbirligi; mysal üçin nädogry pikir edilende (ýapylmaýan) injeksiýa ýok
- Dört sany hakyky tizligi: Standart, Fast (bir tagalla az + esbap ýatlatmalary), Super Fast (ogullyk az + esvaplar ýazmaga çäkli/webb_search/web_fetch), Ultra (grupy gürrüň)
- Ultra v1.10-da topar gürrüňini mejbur edýär: Öňki rolalar → agzalar parallel jogap berýär → häzirki modeli sünteşleýär; agzalaryň pikirleri ýykylýan pikire görä galýar
- Başlanýan ýükde işlemä garşy gelýär; el tarapyndan sürgün edýän süpüriş sürini Standarda goýýar; çykyş eden agzalar ýerine geçirilýär we sowuklama-da yzalanýar, resmi serişde gaýd edýär

## Tizden başlamak

DSH plugini panelinden ýa-da `dsh plugin --profile desktop add dsh-think-speed`-den `dsh-think-speed` goýuň.
Slide we süret satyryny görer ýaly, pikirlenmäge ukyply nusga menyüni aç; Ultra ölçegi/mähsuslygy köşe çaryndaky More → Group Discussion bölüginde düzäň.
Özgür netije ýoluna DSH-ni täzeden başlatmaýan Windowsda ýerli Bun (`~/.bun/bin/bun.exe`) gerek.

## Çykgytlar

DeepSeek Harness stoly we pikirlenmek çalyşlaryny goldaýan nusga; ýerli Bun erkin agza ýoly üçin saýlap-seçen.

## Ýapyklamalar

- Garawul diňi serhesi OpenAI service_tier (DSH adapterinde şeýle meýdan ýok) ibermeýär; Super Fast esbaplary çäkleýär, şol sebäpli faýl okamak ýa-da şell tabşyryklary üçin yzyna geç.
- Microqian2th/dsh-codex-effort-sliderden (MIT) üýtgedilen.

## Lisans we kreditler

[MIT](../../../LICENSE); ýokarky Microqian2th/dsh-codex-effort-slider MIT.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

