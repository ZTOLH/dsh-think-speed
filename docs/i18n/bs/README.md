[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Reasoning & Speed Controls za DSH

Kontrole dubine razmišljanja i brzine u ChatGPT stilu ugrađene su direktno u birač modela DeepSeek Harness. Adaptirano iz Microqian2th/dsh-codex-effort-slider (MIT), zadržavajući svoj klizač za obrazloženje i DOM most dok dodaje nivoe brzine koji zaista mijenjaju zahtjeve plus Ultra grupnu diskusiju.

## Karakteristike

- Klizač Reasoning odražava broj rezoning.efforts i defaultEffort zvaničnog menija; nema injekcije kada modelu nedostaje obrazloženje (fail-open)
- Četiri stvarna nivoa brzine: Standardna, Brza (jedan napor manje + podsjetnici na alat), Super Brza (najmanji napor + alati ograničeni na pisanje/web_search/web_fetch), Ultra (grupna diskusija)
- Od v1.10 Ultra sprovodi grupnu diskusiju: Voditelj dodeljuje uloge → članovi odgovaraju paralelno → trenutni model sintetiše; stavovi članova ostaju u sklopivom rezonovanju
- Osnovni napor sprečava začepljenje; ručno povlačenje klizača vraća brzinu na standardnu; neuspjeli članovi se zamjenjuju i hlađenje se prati, uz povrat na službeni stream

## Brz početak

Instalirajte `dsh-think-speed` sa DSH plugin panela ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni modela koji je sposoban za razmišljanje da vidite klizač i red brzine; konfiguriraj Ultra veličinu/preciznost ispod bočne trake Više → Grupna diskusija.
Za slobodnu traku zaključivanja potreban je lokalni bun na Windows-u (`~/.bun/bin/bun.exe`), bez ponovnog pokretanja DSH-a.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava napore razmišljanja; lokalni Bun opciono za besplatnu traku za članove.

## Uznake

- Izbor brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, pa se vratite za čitanje datoteka ili komande ljuske.
- Adaptirano iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); uzvodno Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

