[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ DSH põhjendamine ja kiiruse kontrollimine

ChatGPT-stüüli mõtlemis sügavus ja kiiruse juhtimine, mis on sisseehitatud otse DeepSeek Harness mudeli valmikule.

## Eesmärgid

- Mõistmise liikuv näitaja peegeldab ametliku menü mõistmist.Püüdlused loetakse ja ei ole ette nähtudMõistmine; mitte süsti, kui mudelil puudub mõistmine (ei avatud)
- Nelja tegelikku kiiruse taset: Standard, Fast (üks pingut vähene + tööriista meelde tuletamine), Super Fast (vähim pingut + tööriist piiratud kirjutamiseks/web_search/web_fetch), Ultra (grupikeskandlus)
- Kuna v1.10 Ultra jõustab rühma arutelu: juhtiv määritab ülesandeid → liikmed vastatakse paralleelselt → praegune mudel sünteetib; liikmete vaateid jäävad kokkuvarisemas põhjendustes
- Alusjõu jõupingutused takistavad ratcheti; käsikäikese liikuva tõmbamise kiiruse ümbermääramine standardis; ebaõnnestunud liikmed asendatakse ja jäädvustatakse, tagasi kukkumine ametliku voolule

## Kiire algus

Installeerige `dsh-think-speed` DSH-i lisapaneelitest või `dsh plugin --profile desktop add dsh-think-speed`'st.
Avage mõttevõimega mudelmenü, et näha liikuva ja kiiruse rida; konfigurage Ultra suurus/täpsus küljekäri "Mõist → Grupi arutelu".
Vabase järelduse tee vajab kohalikku Bun Windowsi (`~/.bun/bin/bun.exe`), ilma DSH uuesti käivitamata.

## Nõuded

DeepSeek Harness töölaua ja mõtteviisi toetab mudel; kohalik Bun on tasuta liikmete liinide jaoks valikuline.

## Märkused

- Kiirusvalik ei saada OpenAI service_tier (DSH-adapteril pole sellist valdkonda); Super Fast piirab tööriistu, seega lülitage faili lugemise või shelli käskude jaoks tagasi.
- Adaptatud Microqian2st/dsh-codex-effort-sliderist (MIT).

## Litsents ja krediidid

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-sliider on MIT.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

