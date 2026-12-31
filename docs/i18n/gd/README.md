[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls airson DSH

Tha smachd air doimhneachd smaoineachaidh agus astar ann an stoidhle ChatGPT a tha ceangailte gu dìreach anns an neach-taghadh modail DeepSeek Harness. Air atharrachadh bho Microqian2th/dsh-codex-effort-slider (MIT), a 'cumail an sleamhnag reusanachaidh agus drochaid DOM aige fhad' s a tha iad a 'cur ìrean astar a tha dha-rìribh ag atharrachadh iarrtasan a bharrachd air deasbad buidhne Ultra.

## Feartan

- Tha sleamhnag reusanachaidh a' sealltainn reusanachadh an clàr oifigeil. tha oidhirpean a 'cunntadh agus air thuaireamEòlais; chan eil stealladh nuair nach eil reusanachadh aig a' mhodail (fàilligeadh fosgailte)
- Ceithir ìrean astar fìor: Standard, Fast (aon oidhirp nas lugha + cuimhneachain innealan), Super Fast (oidhirp as ìsle + innealan cuibhrichte ri sgrìobhadh / web_search / web_fetch), Ultra (deasbad buidhne)
- Bho v1.10 Ultra a 'cur air adhart deasbad buidhne: Bidh Lead a' sannadh dhreuchdan → bidh buill a 'freagairt ann an co-shìnte → tha am modail gnàthach a' dèanamh synthesis; bidh beachdan buill a' fuireach ann an reusanachadh collapsible
- Tha an t-eisdeachd bun-loidhne a 'cur casg air ratcheting; ath-shuidheachadh astar slaidhear làimhe gu Standard; tha buill nach do dh'fhàillig air an àite agus air an leantainn le cooldown, le fallback chun shruth oifigeil

## Tòisich luath

Stàlaich `dsh-think-speed` bhon pannal plugan DSH no `dsh plugin --profile desktop add dsh-think-speed`.
Fosgail clàr modail a tha comasach air reusanachadh gus an sleamhnag agus sreath astar fhaicinn; rèiteachadh meud / mionaideachd Ultra fo bhàr-taobh Tuilleadh → Còmhradh Buidheann.
Tha feum aig an t-slighe co-dhùnaidh saor bho Bun ionadail air Windows (`~/.bun/bin/bun.exe`), gun ath-thòiseachadh DSH.

## Riatanasan

DeepSeek Harness deas-bhòrd agus modail a 'toirt taic do dh' oidhirpean reusanachaidh; Bun ionadail roghainneil airson slighe ball an-asgaidh.

## Notaichean

- Chan eil taghadh astar a 'cur air falbh OpenAI service_tier (chan eil an raon sin aig an adapter DSH); Tha Super Fast a' cuingealachadh innealan, mar sin tionndadh air ais airson leughaidhean faidhle no àithnean sgàil.
- Air a dhealbhadh bho Microqian2th/dsh-codex-effort-slider (MIT).

## Cead & Crìdean

[MIT](../../../LICENSE); tha Microqian2th/dsh-codex-effort-slider a 'dol suas gu MIT.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

