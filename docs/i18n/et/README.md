[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Põhjendus ja kiiruse kontroll DSH jaoks

ChatGPT-stiilis mõtlemis sügavus ja kiirus kontrollid sisestatud otse DeepSeek Harness mudeli valija. kohandatud Microqian2th/dsh-codex-effort-slider (MIT), säilitades oma põhjendus libistaja ja DOM silla lisades samal ajal kiiruse taset, mis tõesti muudavad taotlusi pluss Ultra rühma arutelu.

## Eesmärgid

- Põhjendusliider peegeldab ametliku menüü põhjendust. jõupingutusi arvestatakse ja vaikimisi rakendatakse jõupingutust; süstimist ei tehta, kui mudelil puudub põhjendus (puudulik avamine)
- Nelja tegeliku kiiruse taset: Standard, Fast (üks pingutus vähem + tööriistade meeldetuletused), Super Fast (vähim pingutus + tööriistad piiratud kirjutamise / web_search / web_fetch), Ultra (rühma arutelu)
- Alates versioonist 1.10 Ultra jõustab rühma arutelu: juht määrab rollid → liikmed vastavad paralleelselt → praegune mudel sünteesib; liikmete vaated jäävad kokkupandavaks põhjendamiseks
- Põhiline jõupingutus takistab ratcheting; manuaalne libisev tõmblus taastab kiiruse standardiks; ebaõnnestunud liikmed asendatakse ja jahutatakse, jälgides tagasi ametlikku voolu

## Kiire algus

Installeeri `dsh-think-speed` DSH lisapaneeli või `dsh plugin --profile desktop add dsh-think-speed`-st.
Avage põhjendusvõimelise mudeli menüü, et näha liugeri ja kiiruse rida; seadista külgjoonel Ultra suurus / täpsus Rohkem → Grupi arutelu.
Vaba järeldustee vajab Windows'i kohalikku Bunit (`~/.bun/bin/bun.exe`), ilma DSH-d uuesti käivitamata.

## Nõuded

DeepSeek Harness töölaua ja mõistmist toetava mudeli; kohalik Bun vabatahtlik vaba liikme liini jaoks.

## Märkused

- Kiiruse valik ei saada OpenAI service_tier'i (DSH-adapteril sellist valdkonda pole); Super Fast piirab tööriistu, nii et vahetage faili lugemise või kesta käske tagasi.
- Muundatud Microqian2th/dsh-codex-effort-slider (MIT) järgi.

## Litsents ja krediidid

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider on MIT.

---

Täiendava teabe, ekraanilõpe ja täieliku dokumentaatsiooni saamiseks [Kinnakeelne lihtsustatud lugemine](../../../README.md)

