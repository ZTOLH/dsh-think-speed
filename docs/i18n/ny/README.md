[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-kachitidwe kuganiza kuzama ndi liwiro amazilamulira ophatikizidwa mwachindunji DeepSeek Harness chitsanzo chosankha. Anazolowera kuchokera Microqian2th / dash-codex-kuyesetsa-slider (MIT), kusunga kulingalira ake slider ndi DOM mlatho pamene kuwonjezera liwiro misinkhu kuti kwenikweni kusintha zopempha kuphatikiza Ultra gulu kukambirana.

## Zinthu Zake

- Kukambitsirana slider amaonetsa boma menyu a kukambitsirana.efforts kuwerengera ndi kusakhulupirikaEffort; palibe jekeseni pamene chitsanzo akusowa kukambirana (kulephera-lotseguka)
- Mitundu inayi ya liwiro lenileni: Standard, Fast (ntchito imodzi yocheperako + zikumbutso za chida), Super Fast (kuyesetsa kochepa kwambiri + zida zoletsedwa kulemba / web_search / web_fetch), Ultra (zokambirana pagulu)
- Popeza v1.10 Ultra amakakamiza kukambirana pagulu: Kutsogolera kumapereka maudindo → mamembala amayankha mofananamo → mtundu wapano umaphatikizika; malingaliro a membala amakhala mu kulingalira kosasunthika
- Baseline mphamvu amaletsa ratcheting; Buku slider kukoka resets liwiro Standard; mamembala analephera m'malo ndi cooldown-kutsatiridwa, ndi fallback kwa mtsinje boma

## Yambani Mwamsanga

Ikani `dsh-think-speed` kuchokera DSH pulagi gulu kapena `dsh plugin --profile desktop add dsh-think-speed`.
Tsegulani chitsanzo menyu ndi kulingalira angathe kuona slider ndi liwiro mzere; sintha Ultra kukula / mwatsatanetsatane pansi sidebar More → Gulu Kukambirana.
The ufulu inference msewu amafuna m'dera Bun pa Mawindo (`~/.bun/bin/bun.exe`), popanda restarting DSH.

## Zofunika

DeepSeek Harness desktop ndi chitsanzo chothandizira kulingalira zoyesayesa; Local Bun kusankha kwa membala waulere.

## Zosonyeza

- Kuthamanga kusankha si kutumiza OpenAI service_tier (DSH adaputala alibe munda); Super Fast amaletsa zipangizo, kotero kusinthana mmbuyo kwa wapamwamba akuwerenga kapena chipolopolo malamulo.
- Zosinthidwa kuchokera ku Microqian2th/dsh-codex-effort-slider (MIT).

## Chilolezo & Zopatsidwa

[MIT](../../../LICENSE); kutsogolo kwa Microqian2th/dsh-codex-effort-slider ndi MIT.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

