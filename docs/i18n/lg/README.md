[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Yakyusibwa okuva ku Microqian2th/dsh-codex-effort-slider (MIT), ng'ekuuma reasoning slider ne DOM bridge ate ng'eyongeramu amangu ebisale ebikyusa okusaba awamu n'okukubaganya ebirowoozo mu kibinja kya Ultra.

## Ebintu

- Ekikondo ky'okulowooza kiyoleka enkola y'omutindo gw'ekika kya menu.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Ebitundu ebina eby'obwangu: Standard, Fast (okufuba okukendeezebwako + obujjukizi bw'ekintu), Super Fast (okugezaako okutonotono ennyo + ebikozesebwa okuwandiisa/web_search/web_fetch), Ultra (okukubaganya ebirowoozo mu kibinja)
- Okuva v1.10 Ultra bw'etandikawo okukubaganya ebirowoozo mu kibinja: Omukulembeze awa obuvunaanyizibwa → ab'oluganda baddamu mu ngeri y'emu → enkola y'omu kiseera kino eyongeramu; endowooza z'ab'oluganda zibeera mu ndowooza eyinza okusaanuusibwa
- Ekigendererwa ky'omugaso kiziyiza okubuukabuuka; ekikugu eky'omukono kiddira sipiidi ku mutindo; ebitundu ebyesudde bizzibwawo era ne bikwatagana n'ebbugumu, nga baddayo mu mugendo gw'obwannannyini

## Okutandika Amangu

Teekawo `dsh-think-speed` okuva mu pulogini ya DSH oba `dsh plugin --profile desktop add dsh-think-speed`.
Ggulawo emmeeza ey'ekika ekirina obusobozi bw'okulowooza okulaba olunyiriri lw'omutambuzi n'olw'obunnyogovu; teeka Ultra size/precision wansi wa sidebar More → Group Discussion.
Oluguudo lw'okulowooleza olutongole lwetaaga Bun w'omu kitundu ku Windows (`~/.bun/bin/bun.exe`), awatali kutandika DSH.

## Ebisaanyizo

DeepSeek Harness desktop n'omuze oguyamba okuteesa; Bun w'omunda wa kyeyagalire eri omubaka ow'eddembe.

## Ebimu ku byo

- Obunyonyi bw'obutonde tebutuma OpenAI service_tier (adapta ya DSH terina ttaka ng'eryo); Super Fast eremesa ebyuma, n'olw'ensonga eyo kkakkanya okudda ku fayiro ezisoma oba ebiragiro bya shell.
- Ekyusiddwa okuva ku Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credits

[MIT](../../../LICENSE); waggulu Microqian2th/dsh-codex-effort-slider ye MIT.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

