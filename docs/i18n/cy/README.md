[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

Rheolion dyfnder meddwl a chyflymder o arddull ChatGPT wedi'u hymgorffori'n uniongyrchol yn dewiswr model DeepSeek Harness. Wedi'u haddasu o Microqian2th/dsh-codex-effort-slider (MIT), gan gadw ei slide sy'n rhesymu a phryd DOM wrth ychwanegu lefelau cyflymder sy'n newid ceisiadau mewn gwirionedd ynghyd â thrafodaeth grŵp Ultra.

## Mae'r nodweddion

- Mae'r sleidder rhesymeg yn adlewyrchu rhesymeg y fwydlen swyddogol. mae ymdrechion yn cyfrif a diffyg Effort; dim chwistrelliad pan nad oes rhesymeg ar y model (di-agor)
- Pedair lefel cyflymder go iawn: Safonol, Cyflym (un ymdrech lai + atgofion offer), Super Cyflym
- Ers v1.10 mae Ultra yn gorfodi trafodaeth grŵp: Mae'r Arweinydd yn neilltuo rolau → mae aelodau'n ateb ar y cyd → mae'r model presennol yn synthesu; mae barn yr aelod yn aros mewn rhesymeg collapsible
- Mae ymdrech llinell sylfaenol yn atal ratcheting; mae'r sleidder llaw yn ailosod cyflymder i Safonol; caiff aelodau methu eu disodli a'u tracio ar ôl gwresogi, gyda chadw yn ôl at y ffrwd swyddogol

## Dechreuad cyflym

Gosodwch `dsh-think-speed` o'r panel plug-in DSH neu `dsh plugin --profile desktop add dsh-think-speed`.
Agorwch ddewislen model sy'n gallu rhesymu i weld y sleidder a'r llinell cyflymder; ffurfweddu maint / cywirdeb Ultra o dan bar ochr More → Trafodaeth Grŵp.
Mae angen Bun lleol ar Windows (`~/.bun/bin/bun.exe`) i'r lwybr dyfarniad am ddim, heb ailgychwyn DSH.

## Gofynion

DeepSeek Harness bwrdd gwaith a model sy'n cefnogi ymdrechion rhesymeg; Bun lleol yn ddewisol ar gyfer llinell aelodau am ddim.

## Nodynnau

- Nid yw dewis cyflymder yn anfon OpenAI service_tier (nid oes gan addasiad DSH y maes hwnnw); Mae Super Fast yn cyfyngu ar offer, felly trowch yn ôl am ddarllen ffeil neu orchmynion sglein.
- Wedi'i addasu o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); i fyny'r ffynhonnell Microqian2th/dsh-codex-effort-slider yw MIT.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

