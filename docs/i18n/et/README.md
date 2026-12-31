[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed – DSH arutlus- ja kiiruse juhtelemendid

ChatGPT-stiilis mõtlemise sügavuse ja kiiruse juhtnupud, mis on manustatud otse DeepSeek Harnessi mudelivalijasse. Mugandatud Microqian2th/dsh-codex-effort-sliderist (MIT), säilitades selle arutlusliuguri ja DOM-i silla, lisades samal ajal kiirustasemeid, mis tõesti muudavad taotlusi ja Ultra rühmaarutelu.

## Eesmärgid

- Põhjendusliugur peegeldab ametliku menüü põhjendusi. jõupingutuste arv ja vaikeEffort; sissepritse puudub, kui mudelil puudub põhjendus (tõrgeteta)
- Neli tegelikku kiiruse taset: standardne, kiire (üks pingutus vähem + tööriistade meeldetuletused), ülikiire (väikseim pingutus + tööriistad, mis on piiratud kirjutamiseks/veebiotsinguks/veebi toomiseks), ülimalt (rühmaarutelu)
- Kuna v1.10 Ultra jõustab rühmaarutelu: Juht määrab rollid → liikmed vastavad paralleelselt → praegune mudel sünteesib; liikmete vaated jäävad kokkupandavasse arutluskäiku
- Algtaseme pingutus takistab põrkumist; käsitsi liuguri lohistamine lähtestab kiiruse standardsele; Ebaõnnestunud liikmed asendatakse ja jälgitakse jahtumist ning naasta ametlikule voogu

## Kiire algus

Installige `dsh-think-speed` DSH pistikprogrammide paneelilt või `dsh plugin --profile desktop add dsh-think-speed`.
Avage arutlusvõimeline mudelimenüü, et näha liugurit ja kiiruse rida; konfigureerige ülisuurus/täpsus külgriba all Veel → Rühmavestlus.
Tasuta järeldusriba vajab Windowsis (`~/.bun/bin/bun.exe`) kohalikku Bun'i ilma DSH-d taaskäivitamata.

## Nõuded

DeepSeek Harnessi töölaud ja mudel, mis toetab arutluskäike; kohalik kukkel vabatahtlik tasuta liikmeraja jaoks.

## Märkused

- Kiiruse valik ei saada OpenAI service_tier (DSH-adapteril sellist välja pole); Super Fast piirab tööriistu, nii et lülituge tagasi failide lugemiseks või shellikäsklusteks.
- Kohandatud Microqian2th/dsh-codex-effort-sliderist (MIT).

## Litsents ja krediidid

[MIT](../../../LICENSE); ülesvoolu Microqian2th/dsh-codex-effort-slider on MIT.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

