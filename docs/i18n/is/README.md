[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Rökstæðing og hraðastjórn fyrir DSH

Hægt er að nota hlubúð og hraðaeftirlit í ChatGPT-stíli sem eru innbyggðar beint í DeepSeek Harness módelinn.

## Líkleikar

- Rökstuðulinn speglar rökstuðlun opinberu matseðilsins.Rökstörf teljast og standa fyrirRökstæði; engin innrennsli þegar módelið er ekki með rökstuðu (óað opna)
- Fjórir raunverulegir hraðastigi: Standard, Fast (einn afrekur lægri + tól áminningar), Super Fast (lægsta árekur + tól takmarkaður við skrifum/webbsókn/webbföstu) Ultra (hópur umræða)
- Þar sem v1.10 Ultra krefst hóps umræðu: Leiðslan skipar hlutverki → félagsmenn svara í hliðstæðum → núverandi líkan synthesizes; aðildar skoðanir halda áfram í fallegum rökstuðningi
- Fylgingar á aðalöngu koma í veg fyrir að það sé ekki hægt að hækka; handvirkur dragshraða setur hraðann upp á staðla; felldu meðlimir eru skiptin út og kveikt niður, en aftur er farið til opinberu straumsins.

## Hraða byrjun

Setja upp `dsh-think-speed` úr DSH-plugin pönnunni eða `dsh plugin --profile desktop add dsh-think-speed`.
Opnaðu hugsunarfærða líknimennuefni til að sjá glöðugreininguna og hraðalagið; stilltu Ultra stærð/ nákvæmni undir hliðarljósi Meira → Hópur umræða.
Frjáls niðurstöðubúið þarf staðbundinn Bun á Windows (`~/.bun/bin/bun.exe`), án þess að endurbyrja DSH.

## Þörf

DeepSeek Harness skrifborð og líkan sem styður rökstuðning áreiti; staðbundinn Bun valfrjáls fyrir frjáls félagshlíf.

## Viðskiptablaði

- Hraðval sendir ekki OpenAI service_tier (DSH-adapterinn hefur engin slíka svið); Super Fast takmarkar verkfæri, svo skipta aftur fyrir skráarlestur eða skilskipunar.
- Tillagað frá Microqian2th/dsh-codex-effort-slider (MIT).

## Leyfingar og lán

[MIT](../../../LICENSE); uppström Microqian2th/dsh-codex-leitni-slider er MIT.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

