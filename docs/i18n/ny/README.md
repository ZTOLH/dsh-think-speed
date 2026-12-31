[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - Kukambitsirana & Kuwongolera Kuthamanga kwa DSH

ChatGPT-kachitidwe kuganiza kuya ndi liwiro amazilamulira ophatikizidwa mwachindunji DeepSeek Harness chitsanzo chosankha. Zosinthidwa kuchokera Microqian2th / dash-codex-mphamvu-slider (MIT), kusunga kulingalira ake slider ndi DOM mlatho pamene kuwonjezera liwiro misinkhu kuti kwenikweni kusintha zopempha kuphatikiza Ultra gulu kukambirana.

## Zinthu Zake

- Kukambitsirana slider amaonetsa ndime ya menyu.efforts kuwerengera ndi kusakhulupirikaEffort; palibe jekeseni pamene chitsanzo alibe zifukwa (kulephera-lotseguka)
- Mitundu inayi ya liwiro lenileni: Standard, Fast (kuyesetsa kumodzi kocheperako + zikumbutso za chida), Super Fast (kuyesa kocheperapo + zida zoletsedwa kulemba / web_search / web_fetch), Ultra (zokambirana pagulu)
- Popeza v1.10 Ultra amakakamiza zokambirana pagulu: Kutsogolera kumapereka maudindo → mamembala amayankha mofananamo → mtundu wapano umaphatikizika; malingaliro am'modzi amakhalabe pamalingaliro osakanikirana
- Baseline mphamvu kumathandiza kuti ratcheting; Buku slider kukoka resets liwiro Standard; mamembala analephera m'malo ndi cooldown-kutsatiridwa, ndi fallback kwa mtsinje boma

## Yambani Mwamsanga

Ikani `dsh-think-speed` kuchokera DSH pulagi-pulogalamu gulu kapena `dsh plugin --profile desktop add dsh-think-speed`.
Tsegulani chitsanzo menyu chifukwa-okhoza kuona slider ndi liwiro mzere; sintha Ultra kukula / mwatsatanetsatane pansi sidebar More → Gulu Kukambirana.
The ufulu inference msewu amafuna m'dera Bun pa Mawindo (`~/.bun/bin/bun.exe`), popanda restarting DSH.

## Zofunika

DeepSeek Harness kompyuta ndi chitsanzo kuthandiza kulingalira khama; m'dera Bun optional kwa ufulu membala msewu.

## Zosonyeza

- Kuthamanga kusankha si kutumiza OpenAI service_tier (DSH adaputala alibe munda); Super Fast amaletsa zipangizo, kotero kusinthana mmbuyo kwa wapamwamba akuwerenga kapena chipolopolo malamulo.
- Zosinthidwa kuchokera ku Microqian2th/dsh-codex-effort-slider (MIT).

## Chilolezo & Zopatsidwa

[MIT](../../../LICENSE); mmwamba mtsinje Microqian2th / dsh-codex-ntchito-slider ndi MIT.

---

Kuti mudziwe zambiri, zithunzi ndi zolemba zonse, onani [Kuwerenga Kachichepere Kokwanira](../../../README.md)

