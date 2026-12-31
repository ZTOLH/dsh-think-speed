[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-funga-kumhanya - Kukurukurirana & Kumhanyisa Kudzora kweDSH

ChatGPT-maitiro kufunga kudzika uye nokukurumidza chidhiraivho midzi zvakananga DeepSeek Harness womuenzaniso musarudzo. Adapted kubva Microqian2th / dash-codex-kuedza-slider (MIT), kuchengeta yayo kufunga chinotsvedza uye DOM zambuko apo achiwedzera nokukurumidza mumatunhu kuti chaizvoizvo kuchinja zvikumbiro ndinoiitawo Ultra boka kukurukura.

## Zvinhu

- Kufunga chinotsvedza anoratidza pamutemo Muterere kuti kufunga.efforts kuverenga uye defaultEffort; hapana jekiseni kana muenzaniso asina chikonzero (kusaita-kuzarura)
- Nhanho ina dzomhanya chaidzo: Standard, Fast (kushanda nesimba kushoma + zviyeuchidzo zvechishandiso), Super Fast (kushandira kwakaderera + zvishandiso zvakaganhurirwa kunyora / web_search / web_fetch), Ultra (kurukurirano yeboka)
- Sezvo v1.10 Ultra anosimbisa boka kukurukura: Lead anogovera mabasa → nhengo vanopindura panguva imwe chete → ano womuenzaniso synthesizes; nhengo maonero kugara collapsible kufunga
- Baseline nesimba kunodzivisa ratcheting; Chinyorwa chinotsvedza kudhonza resets nokukurumidza kuti Standard; vakatadza nhengo vari kutsiviwa uye kutonhora-njanji, pamwe fallback kuna pamutemo rukova

## Kutanga Nokukurumidza

Isa `dsh-think-speed` kubva DSH plugin Panel kana `dsh plugin --profile desktop add dsh-think-speed`.
Vhura a reasoning-capable model menu kuti uone slider uye speed row; configure Ultra size/precision under sidebar More → Group Discussion.
The vakasununguka inference mutsetse inoda yomunharaunda Bun musi Windows (`~/.bun/bin/bun.exe`), pasina restarting DSH.

## Zvinodikanwa

DeepSeek Harness desktop uye muenzaniso unotsigira kufunga kwekuedza; Bun yemuno inosarudzwa yenhengo yemahara.

## Mashoko

- Speed kusarudzwa haatumiri OpenAI service_tier (the DSH adapter has no such field); Super Fast kunotadzisa zvishandiso, saka chinja shure faira anoverenga kana goko mirayiro.
- Yakagadziridzwa kubva kuMicroqian2th/dsh-codex-effort-slider (MIT).

## Zviremera & Credits

[MIT]{\displaystyle {MIT}{\textstyle {LICENSE}}}); kumusoro kweMicroqian2th/dsh-codex-effort-slider ndeye MIT.

---

Kuti uwane mamwe mashoko, screenshots uye zvinyorwa zvizere, ona [Full Simplified Chinese README](../../../README.md)

