[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Päättelyn ja nopeuden säätö DSH:lle

ChatGPT-tyylinen ajattelun syvyyden ja nopeuden säätö, suoraan DeepSeek Harnessin mallivalitsimessa. Mukautettu lähteestä Microqian2th/dsh-codex-effort-slider (MIT), säilyttäen päättelyliukusäätimen ja DOM-sillan, lisäten pyyntöjä todella muuttavat nopeustasot ja Ultra-ryhmäkeskustelun.

## Pääominaisuudet

- Päättelyliukusäädin heijastaa virallisen valikon reasoning.efforts-lukumäärää ja defaultEffortia; ei syöttöä kun mallilla ei ole päättelyä (fail-open)
- Neljä todellista nopeustasoa: Standard, Fast (yksi taso matalampi + työkalumuistutukset), Super Fast (matalin taso + työkalut rajattu write/web_search/web_fetch), Ultra (ryhmäkeskustelu)
- Versiosta v1.10 Ultra edellyttää ryhmäkeskustelua: Lead jakaa roolit → jäsenet vastaavat rinnakkain → nykyinen malli yhdistää; jäsennäkymät pysyvät käännettävässä päättelyssä
- Perustaso estää eskaloitumisen; käsin vetäminen palauttaa nopeuden Standardiin; epäonnistuneet jäsenet korvataan ja cooldown seurataan, varana virallinen suora

## Pikakäynnistys

Asenna `dsh-think-speed` DSH-liitännäispaneelista tai `dsh plugin --profile desktop add dsh-think-speed`.
Avaa päättelyä tukevan mallin valikko nähdäksesi liukusäätimen ja nopeusrivin; säädä Ultra-koko/-tarkkuus sivupaneelista Lisää → Ryhmäkeskustelu.
Ilmainen päättelykaista vaatii paikallisen Bunin Windowsissa (`~/.bun/bin/bun.exe`), ilman DSH:n uudelleenkäynnistystä.

## Järjestelmävaatimukset

DeepSeek Harness Desktop ja päättelypanosta tukeva malli; paikallinen Bun valinnainen ilmaista jäsenkaistaa varten.

## Huomautukset

- Nopeusvalinta ei lähetä OpenAI service_tier-kenttää (DSH-sovitin ei sisällä sitä); Super Fast rajaa työkaluja, joten palaa takaisin tiedostojen lukuun tai komentorivikomentoihin.
- Mukautettu lähteestä Microqian2th/dsh-codex-effort-slider (MIT).

## Lisenssi ja kiitokset

[MIT](../../../LICENSE); ylävirran Microqian2th/dsh-codex-effort-slider on MIT.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](../../../README.md)

