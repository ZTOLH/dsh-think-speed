[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Okulowooza & Okufuga Sipiidi ku DSH

ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Ekyusiddwa okuva ku Microqian2th/dsh-codex-effort-slider (MIT), nga ekwata ku reasoning slider ne DOM bridge ate ng'eyongerako amangu ebisale ebiyinza okukyusa okusaba awamu n'okukubaganya ebirowoozo mu kibinja kya Ultra.

## Ebintu

- Ekikondo ky'okulowooza kiyoleka ekiragiro kya menu.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Emitendera ena egy'obwangu: Standard, Fast (okufuba okukendeezebwako + ebyuma ebijjukiza), Super Fast (okufubanga okutonotono + ebikozesebwa ebyomutindo okuwandiika/web_search/web_fetch), Ultra (okukubaganya ebirowoozo mu kibinja)
- Okuva v1.10 Ultra yassaawo okukubaganya ebirowoozo mu kibinja: Omukulembeze awa obuvunaanyizibwa → ab'oluganda baddamu nga bali wamu → ekyokulabirako ekiriko kati kikwatagana; endowooza z'ab'oluganda zibeera mu ndowooza ez'enjawulo
- Okufuba kw'omugaso okuziyiza okukankana; ekirobozo ky'ekikondo eky'omukono kizzaawo sipiidi ku Mutindo; ebitundu ebyesudde bizzibwawo era ne bikeberebwa nga bikola cooldown, n'okudda mu mugendo gw'obwannannyini

## Okutandika Amangu

Yingiza `dsh-think-speed` okuva mu ppaaka ya DSH plug-in oba `dsh plugin --profile desktop add dsh-think-speed`.
Ggulawo omutindo gw'empisa oguyamba okuteesa okulaba olunyiriri lw'ekikondo n'olugambo olw'obunnyogovu; teeka obugazi/obutuufu bwa Ultra wansi w'omuggo ogw'ebbali More → Group Discussion.
Ekkubo ly'okuteebereza ery'eddembe lyetaaga Bun w'omu kitundu ku Windows (`~/.bun/bin/bun.exe`), nga terina kutandikawo DSH.

## Ebisaanyizo

DeepSeek Harness desktop ne model eyamba mu kunnyonnyola; Bun w'omu kitundu wa ddembe eri omubaddewo.

## Ebimu ku byo

- Obunyonyi bw'obutonde tebutuma OpenAI service_tier (ekikugu kya DSH tekirina kitundu ekyo); Super Fast ekugira ebyuma, kale kiddamu okuzannya fayiro oba ebiragiro bya shell.
- Ekigobererwa okuva mu Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credits

[MIT](../../../LICENSE); waggulu wa Microqian2th/dsh-codex-effort-slider ye MIT.

---

Okumanya ebisingawo, ebifaananyi by'ekizikiza n'ebitabo byonna, laba [ENKULU EY'OBUCHINJA Obwanguyiddwa](../../../README.md)

