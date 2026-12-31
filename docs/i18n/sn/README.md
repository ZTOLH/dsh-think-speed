[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-funga-kumhanya ⁇ Kufunga & Kumhanyisa Kudzora kweDSH

ChatGPT-maitiro kufunga kudzika uye nokukurumidza chidhiraivho midzi zvakananga DeepSeek Harness womuenzaniso picker. Yakashandurwa kubva Microqian2th / dash-codex-kuedza-slider (MIT), kuchengeta yayo kufunga chinotsvedza uye DOM zambuko apo achiwedzera nokukurumidza mumatunhu kuti chaizvoizvo kuchinja zvikumbiro ndinoiitawo Ultra boka kukurukura.

## Zvinhu

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open) Zvikanganiso zvinokonzerwa nekukanganisa
- Nhanho ina dzechokwadi dzekumhanyisa: Standard, Fast (kushanda nesimba kushoma + zviyeuchidzo zvechishandiso), Super Fast (kushomeka kwekuedza + zvishandiso zvakaganhurirwa kunyora / web_search / web_fetch), Ultra (kurukurirano yeboka)
- Kubvira v1.10 Ultra anosimbisa boka kukurukura: Lead anogovera mabasa → nhengo kupindura panguva imwe chete → ano womuenzaniso synthesizes; nhengo maonero kugara collapsible kufunga
- Baseline nesimba kunodzivisa ratcheting; Chinyorwa chinotsvedza kudhonza resets kumhanya kuna Standard; vakakundikana nhengo dzinoshandurwa uye kutonhora-tracked, pamwe fallback kuti yepamutemo rukova

## Kutanga Nokukurumidza

Isa `dsh-think-speed` kubva DSH plugin Panel kana `dsh plugin --profile desktop add dsh-think-speed`.
Vhura a reasoning-capable model menu kuti uone slider uye speed row; configure Ultra size/precision under sidebar More → Group Discussion.
The vakasununguka inference mutsetse inoda dzomunharaunda Bun musi Windows (`~/.bun/bin/bun.exe`), pasina restarting DSH.

## Zvinodikanwa

DeepSeek Harness desktop uye muenzaniso unotsigira kufunga kwekuedza; Bun yemuno inosarudzwa yenhengo yemahara.

## Mashoko

- Speed kusarudzwa hakutumiri OpenAI service_tier (the DSH adapter has no such field); Super Fast rinorambidza zvishandiso, saka chinja shure faira anoverenga kana goko mirayiro.
- Yakagadziridzwa kubva kuMicroqian2th/dsh-codex-effort-slider (MIT).

## Zviremera & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ndeye MIT.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

