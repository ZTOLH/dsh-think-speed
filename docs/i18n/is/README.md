[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Rökstuðningur og hraðastýringar fyrir DSH

Hugsunardýpt og hraðastýringar í ChatGPT-stíl sem eru felldar beint inn í DeepSeek Harness módelvalsann. Aðlagað frá Microqian2th/dsh-codex-effort-slider (MIT), heldur rökstuðningsrennibrautinni og DOM-brúnni á meðan bætt er við hraðastigum sem raunverulega breyta beiðnum auk Ultra hópumræðna.

## Líkleikar

- Reasoning renna speglar rökstuðning opinberu valmyndarinnar. viðleitni telja og defaultEffort; engin innspýting þegar líkanið skortir rökstuðning (fail-open)
- Fjögur raunhraðastig: Standard, Fast (einni tilraun lægri + verkfæri áminningar), Super Fast (lægsta átak + verkfæri takmarkað við að skrifa/web_search/web_fetch), Ultra (hópumræður)
- Þar sem v1.10 Ultra framfylgir hópumræðu: Forstöðumaður úthlutar hlutverkum → meðlimir svara samhliða → núverandi líkan myndar; skoðanir meðlima haldast í fellanlegum rökstuðningi
- Grunnátak kemur í veg fyrir skrall; handvirkt rennadrag endurstillir hraða í Standard; misheppnuðum meðlimum er skipt út og fylgst með kælingu, með fallback í opinbera strauminn

## Hraða byrjun

Settu upp `dsh-think-speed` frá DSH viðbótaborðinu eða `dsh plugin --profile desktop add dsh-think-speed`.
Opnaðu módelvalmynd með rökhugsun til að sjá sleðann og hraðaröðina; stilla ofurstærð/nákvæmni undir hliðarstikunni Meira → Hópumræður.
Ókeypis ályktunarbrautin þarf staðbundna Bun á Windows (`~/.bun/bin/bun.exe`), án þess að endurræsa DSH.

## Þörf

DeepSeek Harness skjáborð og líkan sem styður rökhugsun; staðbundin Bun valfrjáls fyrir ókeypis meðlimabraut.

## Viðskiptablaði

- Hraðaval sendir ekki OpenAI service_tier (DSH millistykkið hefur ekkert slíkt svæði); Super Fast takmarkar verkfæri, svo skiptu til baka til að lesa skrár eða skeljaskipanir.
- Aðlagað frá Microqian2th/dsh-codex-effort-slider (MIT).

## Leyfingar og lán

[MIT](../../../LICENSE); andstreymis Microqian2th/dsh-codex-effort-slider er MIT.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

