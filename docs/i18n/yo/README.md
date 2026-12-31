[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls fún DSH

Awọn iṣakoso ijinle ati iyara ironu ti aṣa ChatGPT ti a fi sinu taara ninu oluṣeto awoṣe DeepSeek Harness. Ti ṣe deede lati Microqian2th/dsh-codex-effort-slider (MIT), fifi igigirisẹ sisun rẹ ati afara DOM lakoko ti o n ṣafikun awọn ipele iyara ti o yipada awọn ibeere ni otitọ pẹlu ijiroro ẹgbẹ Ultra.

## Àwọn Àmì

- Igbesoke onigbọwọ ṣe afihan ifọkanbalẹ ti akojọ aṣayan osise.Igbese iṣiro ati aiyipadaIgbese; ko si abẹrẹ nigbati awoṣe ko ba ni idiwọn (ṣiṣe-ṣiṣe)
- Awọn ipele iyara gidi mẹrin: Standard, Fast (iṣoro kekere kan + awọn olurannileti irinṣẹ), Super Fast (iṣiṣe ti o kere julọ + awọn irinṣẹ ti o ni ihamọ si kikọ / web_search / web_fetch), Ultra (awọn ijiroro ẹgbẹ)
- Lati igba ti v1.10 Ultra n fi agbara mu ijiroro ẹgbẹ: Oludari pin awọn ipa → awọn ọmọ ẹgbẹ dahun ni igbakanna → awoṣe lọwọlọwọ ṣe akopọ; awọn iwoye ọmọ ẹgbẹ duro ni ero ti o ṣubu
- Baseline akitiyan seese ratcheting; Afowoyi slider idaduro resets iyara to Standard; kuna awọn ọmọ ẹgbẹ ti wa ni rọpo ati ki o cooldown-tracked, pẹlu fallback si osise ṣiṣan

## Ẹsẹ̀kẹsẹ̀ Yí Iṣẹ́ Dání

Fi `dsh-think-speed` sori ẹrọ lati panẹli ohun itanna DSH tabi `dsh plugin --profile desktop add dsh-think-speed`.
Ṣii akojọ aṣayan awoṣe ti o ni agbara lati wo slider ati ila iyara; tunto iwọn Ultra / titọ labẹ ọpa ẹgbẹ More → Iwadii Ẹgbẹ.
Ojú-ọ̀nà àbájáde tí kò gba owó nílò Bun ti abẹ́lé lórí Windows (`~/.bun/bin/bun.exe`), láìsí títún DSH ṣe.

## Àwọn Ohun Tí A Nílò

DeepSeek Harness deskitọpu ati awoṣe ti o ṣe atilẹyin awọn igbiyanju iṣaro; agbegbe Bun aṣayan fun ila ọmọ ẹgbẹ ọfẹ.

## Àwọn àlàyé

- Aṣayan iyara ko firanṣẹ OpenAI service_tier (awọn DSH adapter ko ni iru aaye); Super Fast ṣe ihamọ awọn irinṣẹ, nitorinaa yipada pada fun kika faili tabi awọn aṣẹ shell.
- A ṣe atunṣe lati Microqian2th/dsh-codex-effort-slider (MIT).

## Ètò àti Àǹfààní

[MIT](../../../LICENSE); ìgùn Microqian2th/dsh-codex-effort-slider jẹ MIT.

---

Fún ìsọfúnni síwájú sí i, àwọn àwòrán àpapọ̀ àti ìwé tó kún fún ẹ̀rí, wo [ÀWỌN Ẹ̀SÍ TÓ WÒ DÁKÙTÚ Lórí èdè Ṣáínà](../../../README.md)

