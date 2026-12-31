[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Rökhugsun og hraðastýringar fyrir DSH

ChatGPT-stíl hugsunar dýpt og hraða stjórna innbyggð beint í DeepSeek Harness líkan vali. Aðlöguð frá Microqian2th/dsh-codex-effort-slider (MIT), halda rökstuðningi sínum sveifara og DOM brú á meðan að bæta hraða stigum sem raunverulega breyta beiðnum auk Ultra hóp umræðu.

## Líkleikar

- Rökhugsun sveifillinn endurspeglar röksun opinberar matseðilsins. átak telja og sjálfgefið Effort; engin sprauta þegar líkanin skortir rökhugsunar (fallið-opnað)
- Fjórir raunverulegir hraðastigi: Standard, Fast (ein áreynsla lægri + tól áminningar), Super Fast (lægsta áreynslan + verkfæri takmörkuð við að skrifa / web_search / web_fetch), Ultra (hópsumræður)
- Síðan útgáfa 1.10 Ultra framfylgir hópum umræðu: Lead tilskilar hlutverk → meðlimir svara samhliða → núverandi líkan synthesizes; meðlimur skoðanir dvelja í samanbrjótanlegum rökhugsun
- Grunnlína áreynsla kemur í veg fyrir ratcheting; handvirk gljúfrar drag endurstilla hraða til staðal; mistekinn meðlimir eru skipt út og kólnun-tracked, með fallback að opinberri straumi

## Hraða byrjun

Setja upp `dsh-think-speed` frá DSH viðbót paneli eða `dsh plugin --profile desktop add dsh-think-speed`.
Opnaðu rökhugsunarhæfan líkan valmynd til að sjá skyndimann og hraðahraða; stilltu Ultra stærð / nákvæmni undir hliðarlínunni Meira → Hópsumræður.
Ókeypis ályktanir lane þarf staðbundinn Bun á Windows (`~/.bun/bin/bun.exe`), án þess að endurræsa DSH.

## Þörf

DeepSeek Harness skjáborð og líkan sem styður rökhugsun; staðbundinn Bun valfrjáls fyrir frjálsan félaga.

## Viðskiptablaði

- Hraðaval sendir ekki OpenAI service_tier (DSH tengi hefur ekkert slíkt svið); Super Fast takmarkar verkfæri, svo skipta aftur fyrir skráarlestur eða skjaldskipti.
- Aðlöguð frá Microqian2th/dsh-codex-effort-slider (MIT).

## Leyfingar og lán

[MIT](../../../LICENSE); upp á móti Microqian2th/dsh-codex-effort-slider er MIT.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

