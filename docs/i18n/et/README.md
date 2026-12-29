[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Mõjus ja kiiruskontroll DeepSeek Harness jaoks

ChatGPT-stiilne mõjus ja kiiruskontroll, mis on suunatud DeepSeek Harnessi modeli valikus. Pärit kogu Microqian2th/dsh-codex-effort-slider (MIT), kui toetab mõjuslikku sliderit ja DOM bridge'i, lisades kiiruse tasemeid, mis tõesti muudavad soovitusi ning Ultra gruppide arutamist.

## Eesmärgid

- Mõjus slider vastab ametliku menüü mõjus.efforts kogumise ja defaultEffort; kui model ei toeta mõjusid (kustutamine)
- Nelja reaalse kiiruse taseme: Standard, Kiire (üks mõju vähem + töövahendid), Super Kiire (kõige väiksem mõju + töövahendid piiratud kirjutamisele/web_search/web_fetch), Ultra (grupi arutamine)
- V1.10 pärast Ultra kohustab gruppide arutamist: Joonistaja määrab rollid → liikmed vastavad paralleelselt → praegune model ühendab; liikmete vaateid jääb kokkuvõtliku mõjuseks
- Alusmõju hõlmab raskustega; käsitsi slideri liigutamine tagab kiiruse tagasivõtmise Standardi; ebaõnnestunud liikmed on asendatud ja kohtumise järgi järelkäivitatakse, kui vajalik, tagasi ametliku järjekorraga

## Kiire algus

Installeeri `dsh-think-speed` DSH plugini paneelilt või `dsh plugin --profile desktop add dsh-think-speed`.
Avage mõjutava modeli menüü, et näha sildi ja kiiruse rea; seadista Ultra suurus/teaduslikkus sidebalki „Roostu“ → „Gruppide arutelu“.
Vaba arvutamise kana vajab loodud Bun'i Windowsis (`~/.bun/bin/bun.exe`), eitamata DSH'i käivitamist.

## Nõuded

DeepSeek Harness põhja ja toetus, mis toetab arutelu; loodud Bun on valikuline vaba liikme kana puhul.

## Märkused

- Kiiruse valik ei saa OpenAI service_tier (DSH adapteri ei ole sellist välimust); Super Fast piirab tööriistaid, seetõttu tagasi võtta failide lugemiseks või shelle käskmisteks.
- Mikroqian2th/dsh-codex-effort-slider (MIT) alusel.

## Litsents ja krediidid

[MIT](../../../LICENSE); ülemineklik Mikroqian2th/dsh-codex-effort-slider on MIT.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

