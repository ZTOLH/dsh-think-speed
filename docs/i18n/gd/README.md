[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls airson DSH

Tha smachd domhainn agus astar smaoineachadh ann an stoidhle ChatGPT a 'cur a-steach gu dìreach anns a' phìos dealbhan DeepSeek Harness. Air a atharrachadh bho Microqian2th / dsh-codex-effort-slider (MIT), a 'cumail a slider resonament agus drochaid DOM aige fhad' s a tha iad a 'cur ìrean astar ris a dh 'atharraich iarrtasan fìor a bharrachd air deasbad buidhne Ultra.

## Feartan

- Tha slider resonament a ' nochdadh resonament an menu oifigeil.
- Ceithir ìre astar fìor: Stàladh, luath (aon oidhirp nas lugha + cuimhneachain inneal), Super Fast (oidhirp as ìsle + innealan a tha cuingealaichte gu sgrìobhadh / web_search/web_fetch), Ultra (deasbad buidhne)
- Leis gu bheil v1.10 Ultra a 'cur an gnìomh deasbad buidhne: Bidh stiùiriche a' tabhann dreuchdan → bidh buill a 'freagairt ann an co-chruinneil → tha am modail làithreach a' dèanamh sintèise; bidh beachdan buill a' fuireach ann an resonadh collapsible
- Bidh an obair bhun-loidhne a 'cur casg air ratchetting; bidh astar drag slider làimhe ath-shuidheachadh gu Standard; thèid buill neo-fhilltean a chur an àite agus thèid sùil air fuarachadh, le lùib air an sruth oifigeil

## Tòisich luath

Cuir `dsh-think-speed` a-steach bhon phanaill plugins DSH no `dsh plugin --profile desktop add dsh-think-speed`.
Fosgail menu modail a tha comasach air resonadh gus an sleadar agus an sreath astar fhaicinn; rèiteachadh Ultra meud / cruinneas fo barra taobh More → còmhradh buidhne.
Feumaidh an slighe deachaidh saor Bun ionadail air Windows (`~/.bun/bin/bun.exe`), gun ath-thòiseachadh DSH.

## Riatanasan

DeepSeek Harness deasg agus modail a 'toirt taic do dh'oidhirpean resonament; Bun ionadail roghainneil airson làn-làimhe ball an-asgaidh.

## Notaichean

- Chan eil taghadh astar a 'sgaoileadh OpenAI service_tier (chan eil raon den leithid aig an adapter DSH); Tha Super Fast a' cuingealachadh innealan, mar sin thoir air ais airson leughadh faidhlichean no òrdughan shell.
- Air a ghnàthachadh bho Microqian2th/dsh-codex-effort-slider (MIT).

## Cead & Crìdean

[MIT](../../../LICENSE); air adhart Microqian2th / dsh-codex-uidhir-slider tha MIT.

---

Airson tuilleadh mionaideach, dealbh-sgrìn agus sgrìobhainn iomlan, faic an [Còmhlan le bhith a 'leughadh Sìneach sìmplidh](../../../README.md)

