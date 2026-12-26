[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · **Suomi** · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); ylävirran Microqian2th/dsh-codex-effort-slider on MIT.

---

Kaikki yksityiskohdat, kuvakaappaukset ja tekniset muistiinpanot löytyvät tiedostosta [Täydellinen kiinankielinen dokumentaatio](README.md)

