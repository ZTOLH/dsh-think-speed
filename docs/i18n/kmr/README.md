[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

Çavdêriya kûrahiya fikrî û leza chatGPT-style rasterast di hilbijêrê modela DeepSeek Harness de tê dayîn. Ji Microqian2th / dsh-codex-effort-slider (MIT) ve hatiye wergirtin, slideya wê ya ramanê û pirê DOM digire, herweha asta lezgînî zêde dike ku bi rastî daxwazên guhertinê diguhere plus nîqaşên koma Ultra.

## Taybetî

- Slideya hizirkirinê hizirkirina menûya fermî nîşan dide. hewldanên hesab û defaultEffort; no derziyê dema ku modela hizirkirina tune ye (ne-vekirî)
- Çar astên leza rastîn: Standard, Fast (yek hewldan kêmtir + bîranînên amûr), Super Fast (hewldanê herî kêm + amûrên ku ji bo nivîsandin / web_search / web_fetch sînordar in), Ultra (xebata komî)
- Ji ber ku v1.10 Ultra nîqaşên komî pêk tîne: Rêber rola xwe dide → endam bi hev re bersîv didin → modela heyî sentez dikin; nêrînên endam di hiqûqê de dimînin
- Baseline effort pêşî ratcheting; manual slider drag resets speed to Standard; endamên têk çûye bi şûna û cooldown-tracked, bi fallback ji bo stream fermî

## Destpêkirina Zû

`dsh-think-speed` ji panelê plugin DSH an `dsh plugin --profile desktop add dsh-think-speed` saz bike.
Ji bo dîtina rêza slide û lezgîn, menûya modela bi hişmendiya hişmend vekin; Size / Precision Ultra li jêr barê kêleka More → Gotûbêja komî saz bikin.
The free inference lane pêdiviya Bun herêmî li ser Windows (`~/.bun/bin/bun.exe`), bêyî ku ji nû ve destpêkirina DSH.

## Pêdiviyên

DeepSeek Harness desktop û modelek piştgiriya hewldanên aqilmend; Bunê herêmî bo rêya endamên belaş vebijark e.

## Notên

- Hilbijartina lezgînî ne dişîne OpenAI service_tier (adapterê DSH-yê ew qad tune ye); Super Fast amûrên sînordar dike, ji ber vê yekê vegere bo xwendinên pel an fermanên shell.
- Ji Microqian2th/dsh-codex-effort-slider (MIT) hate wergirtin.

## License & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT e.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

