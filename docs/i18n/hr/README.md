[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-think-speed ⁇ Razumiranje i kontrole brzine za DSH

ChatGPT-stila kontrole dubine razmišljanja i brzine ugrađene direktno u DeepSeek Harness model pickera. Adaptiran iz Microqian2th / dsh-codex-effort-slider (MIT), održava svoj razumski slider i DOM most dok dodaju brzine razine koje stvarno mijenjaju zahtjeve plus Ultra grupne rasprave.

## Označenja

- U slideru razuma prikazuje raspravu službenog menija.Spremnje se broje i podrazumijevaju Napore; nema injekcije kada model nema razuma (ne otvara)
- Četiri realna brzina: Standard, Fast (jedan napora manje + alat podsjeća), Super Fast (najniži napora + alata ograničeni na pisanje / web_search/web_fetch), Ultra (grupne rasprave)
- Od v1.10 Ultra primjenjuje grupnu raspravu: Voditelj dodjeljuje uloge → članovi odgovore paralelno → sadašnji model sintetizira; članovi pogledi ostaju u kolabilnom razumu
- U skladu s člankom 4. stavkom 1. točka 3..

## Brz početak

Ugrađite `dsh-think-speed` iz DSH-a ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni za modele koji mogu razmotriti kako biste vidjeli gledanje i red brzine; konfigurirajte Ultra veličinu/točnost u stranici Više → Grupa rasprave.
Slobodno inferencijska staza zahtijeva lokalnu Bun na Windows-u (`~/.bun/bin/bun.exe`), bez restartiranja DSH.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava raspravljanje; lokalni Bun opcionalno za besplatan član.

## Unimka

- Odabira brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, pa se prebaci natrag za čitanje datoteka ili zapovijedi shella.
- Prilagodno iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-uspešni slider je MIT.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

