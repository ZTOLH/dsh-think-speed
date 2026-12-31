[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razmišljanje i kontrola brzine za DSH

Kontrola dubine razmišljanja i brzine u stilu ChatGPT ugrađena je izravno u DeepSeek Harness modelni odabirnik.

## Označenja

- Slider razmatranja odražava razmatranje službenog menija. napori se računaju i podrazumijevaju; nema ubrizgavanja kada model nema razmatranje (neuspješno otvoreno)
- Četiri stvarne razine brzine: Standard, Fast (jedan napor manje + podsjetnici alata), Super Fast (najmanji napor + alati ograničeni na pisanje/web_search/web_fetch), Ultra (grupna rasprava)
- Od verzije 1.10 Ultra primjenjuje grupnu raspravu: vodstvo dodjeljuje uloge → članovi odgovaraju paralelno → trenutni model sintetizira; stavovi članova ostaju u složenom razmišljanju
- Osnovni napor sprječava kretanje; ručni klizač vuče resets brzinu na standardnu; propali članovi su zamijenjeni i cooldown-tracked, s fallback na službenom struji

## Brz početak

Instaliraj `dsh-think-speed` iz DSH ploče ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni modela koji je sposoban za razmatranje kako biste vidjeli klizač i red brzine; konfigurirajte Ultra veličina / preciznost pod bočnom trakama Više → Grupna rasprava.
Besplatna linija zaključivanja zahtijeva lokalni Bun na Windows (`~/.bun/bin/bun.exe`), bez restarta DSH-a.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava napore razmatranja; lokalni Bun opcionalno za besplatne članove.

## Unimka

- Odabir brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, tako da se prebacite natrag za čitanje datoteka ili naredbe oklopa.
- Adaptiran iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

