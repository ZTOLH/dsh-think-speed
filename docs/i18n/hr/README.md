[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Rezoniranje i kontrola brzine za DSH

Kontrole dubine i brzine razmišljanja u stilu ChatGPT-a ugrađene izravno u birač modela DeepSeek Harness. Prilagođeno iz Microqian2th/dsh-codex-effort-slider (MIT), zadržavajući svoj klizač za obrazloženje i DOM most uz dodavanje razina brzine koje stvarno mijenjaju zahtjeve plus Ultra grupnu raspravu.

## Označenja

- Reasoning klizač odražava obrazloženje službenog izbornika.efforts count i defaultEffort; nema ubrizgavanja kada modelu nedostaje obrazloženje (otvoreno kod kvara)
- Četiri stvarne razine brzine: standardna, brza (jedan napor niži + podsjetnici alata), super brza (najmanji napor + alati ograničeni na pisanje/web_search/web_fetch), ultra (grupna rasprava)
- Od v1.10 Ultra provodi grupnu raspravu: Vođa dodjeljuje uloge → članovi odgovaraju paralelno → trenutni model sintetizira; pogledi članova ostaju u sklopivom obrazloženju
- Osnovni napor sprječava zapinjanje; ručno povlačenje klizača vraća brzinu na standardnu; neuspjeli članovi se zamjenjuju i prate hlađenje, uz povratak na službeni stream

## Brz početak

Instalirajte `dsh-think-speed` s ploče DSH dodataka ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite izbornik modela s mogućnostima rezoniranja kako biste vidjeli klizač i redak brzine; konfigurirajte Ultra size/precision ispod bočne trake Više → Grupna rasprava.
Slobodna staza zaključivanja treba lokalni Bun na Windowsima (`~/.bun/bin/bun.exe`), bez ponovnog pokretanja DSH-a.

## Zahtjevi

DeepSeek Harness radna površina i model koji podržava napore rasuđivanja; lokalna punđa opcionalno za besplatnu stazu za članove.

## Unimka

- Odabir brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, pa se vratite za čitanje datoteka ili naredbe ljuske.
- Prilagođeno iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); uzvodno Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

