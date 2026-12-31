[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - Rhesymu a Rheolaethau Cyflymder ar gyfer DSH

Rheolyddion dyfnder a chyflymder meddwl arddull ChatGPT wedi'u hymgorffori'n uniongyrchol yn y codwr model DeepSeek Harness. Wedi'i addasu o Microqian2th/dsh-codex-effort-slider (MIT), gan gadw ei llithrydd rhesymu a phont DOM wrth ychwanegu lefelau cyflymder sy'n newid ceisiadau yn wirioneddol ynghyd â thrafodaeth grŵp Ultra.

## Mae'r nodweddion

- Mae llithrydd rhesymu yn adlewyrchu cyfrif rhesymu.ymdrechion y ddewislen swyddogol a rhagosodiadYmdrech; dim pigiad pan nad oes gan y model resymu (methu-agored)
- Pedair lefel cyflymder go iawn: Safonol, Cyflym (un ymdrech yn is + nodiadau atgoffa offer), Super Fast (ymdrech lleiaf + offer wedi'u cyfyngu i ysgrifennu/web_search/web_fetch), Ultra (trafodaeth grŵp)
- Gan fod v1.10 Ultra yn gorfodi trafodaeth grŵp: Arwain yn aseinio rolau → aelodau'n ateb ochr yn ochr → model cyfredol yn syntheseiddio; mae barn aelodau yn aros mewn rhesymu sy'n cwympo
- Mae ymdrech sylfaenol yn atal clicied; llusgo llithrydd llaw ailosod cyflymder i Safonol; mae aelodau a fethwyd yn cael eu dirprwyo a'u holrhain, gydag wrth gefn i'r ffrwd swyddogol

## Dechreuad cyflym

Gosod `dsh-think-speed` o'r panel ategyn DSH neu `dsh plugin --profile desktop add dsh-think-speed`.
Agorwch ddewislen fodel sy'n gallu rhesymu i weld y llithrydd a'r rhes cyflymder; ffurfweddu maint/trachywiredd Ultra o dan y bar ochr Mwy → Trafodaeth Grŵp.
Mae angen Bun lleol ar Windows (`~/.bun/bin/bun.exe`) ar y lôn gasglu am ddim, heb ailgychwyn DSH.

## Gofynion

bwrdd gwaith DeepSeek Harness a model sy'n cefnogi ymdrechion rhesymu; Bun lleol yn ddewisol ar gyfer lôn aelodau am ddim.

## Nodynnau

- Nid yw dewis cyflymder yn anfon OpenAI service_tier (nid oes gan yr addasydd DSH faes o'r fath); Mae Super Fast yn cyfyngu ar offer, felly trowch yn ôl i ddarllen ffeiliau neu orchmynion cregyn.
- Wedi'i addasu o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); Microqian2th/dsh-codex-ymdrech-sleidr i fyny'r afon yw MIT.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

