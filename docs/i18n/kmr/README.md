[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls ji bo DSH

Kontrolên kûrî û lezê yên bi şêwaza ChatGPT-style ku rasterast di hilbijêrê modela DeepSeek Harness de têne avakirin.

## Taybetî

- Reasoning slider nîşan dide ku menûya fermî ya ragihiyê ye.Hêzên hejmartin û defaultEfort; tu derbîneke dema ku modelê ji sedemê bê (ne vekirî)
- Çar astên lezê yên rastîn: Standard, Fast (yek hewldan kêmtir + amûrên bîranîna), Super Fast (hewldan herî kêm + amûr bi sînor ji bo nivîsandinê / web_search/web_fetch), Ultra (bêgotinên kom)
- Ji ber ku v1.10 Ultra bandorê nîqaşên komî: Lead roles dide → endamên bersîv lihevhatî → model niha sintîz dike; dîtinên endam di rabbijandina kolable dimînin
- Destpêkirina serî li rêya bingehîn asteng dike; speed drag slide manual resets to Standard; endamên têkçûnê tên guhertin û cooldown-tracked, bi fallback to stream fermî

## Destpêkirina Zû

`dsh-think-speed` ji panelê plug-in DSH an jî `dsh plugin --profile desktop add dsh-think-speed` saz bike.
Menûya modelê ya bi sedemê ku dikare bibe vekirî ji bo dîtina slide û rêza lezgîn; di bin barê aliyê More → Diskusyonê de size / Precision Ultra konfigure bikin.
The free inference lane pêwîst Bun herêmî li Windows (`~/.bun/bin/bun.exe`), bêyî ku DSH ji nû ve dest pê bike.

## Pêdiviyên

DeepSeek Harness desktop û modelê piştgiriya xebatên ragihiştinê; Bun herêmî ji bo rêya free endamî vebijêrk e.

## Notên

- Hilbijartinê speed neşîne service_tier OpenAI (adapter DSH tune ye ku pola wiha); Super Fast rêzên tool, da ku veguherînin ji bo lêdanên pel an fermanên shell.
- Ji Microqian2th/dsh-codex-effort-slider (MIT) hatiye guhertin.

## License & Credits

[MIT](../../../LICENSE); Upstream Microqian 2th / dsh-codex-serêdan-slide MIT e.

---

Ji bo hûrgilîyên bêhtir, screenshots û belgeyên temam, li ser [README Çînî ya Bi Serûbî](../../../README.md)

