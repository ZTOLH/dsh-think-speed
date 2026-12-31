[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razumevanje i kontrola brzine za DSH

ChatGPT stil razmišljanja dubine i brzine kontrole ugrađen direktno u DeepSeek Harness model picker. Adaptiran iz Microqian2th/dsh-codex-effort-slider (MIT), zadržavajući svoj rezonovanje klizač i DOM most dok dodavanje brzina nivoa koji stvarno promijeniti zahtjeve plus Ultra grupa diskusija.

## Karakteristike

- Slider razmatranja odražava razmatranje zvaničnog menija.
- Četiri nivoa stvarne brzine: Standard, Fast (jedan napor manje + podsjetnici alata), Super Fast (najmanji napor + alati ograničeni na pisanje/web_search/web_fetch), Ultra (grupna rasprava)
- Od verzije 1.10 Ultra primenjuje grupnu diskusiju: Vođa dodjeljuje uloge → članovi odgovaraju paralelno → trenutni model sintetizira; stavovi članova ostaju u sklopivom razmišljanju
- Osnovni napor sprečava skretanje; ručni klizač za vuču resetuje brzinu na standardnu; oštećeni članovi se zamjenjuju i prate tokom hlađenja, uz povratak u službeni tok

## Brz početak

Instaliraj `dsh-think-speed` iz DSH plugin panela ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni modela koji je sposoban za razmatranje da biste videli klizač i red brzine; konfigurirajte Ultra veličina / preciznost pod bočnom trakama Više → Grupna rasprava.
Slobodna inferencijska traka treba lokalni Bun na Windows-u (`~/.bun/bin/bun.exe`), bez restarta DSH.

## Zahtjevi

DeepSeek Harness radna površina i model koji podržava napore razmatranja; lokalni Bun je opcionalan za besplatne članove.

## Uznake

- Izbor brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, tako da se prebacite nazad za čitanje datoteka ili komande ljuske.
- Adaptiran iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

