[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razum i kontrola brzine za DSH

Kontroli dubine i brzine razmišljanja ChatGPT-style ugrađeni direktno u DeepSeek Harness model picker. Adaptiran iz Microqian2th / dsh-codex-effort-slider (MIT), održavajući svoj razumski slider i DOM most dok dodaju nivoe brzine koji stvarno menjaju zahtjeve plus Ultra grupne diskusije.

## Karakteristike

- Slizanje razloge odražava raspravu službenog menija.Sfort count and defaultUtrge; nema injekcije kada model nema razloge (ne otvara se)
- Četiri nivoa realne brzine: Standard, Fast (jedan napora manji + alat podsjeća), Super Fast (najniži napora + alata ograničeni na pisanje/web_search/web_fetch), Ultra (grupna rasprava)
- Od v1.10 Ultra primjenjuje grupnu raspravu: Voditelj dodjeljuje uloge → članovi odgovore paralelno → trenutni model sintetizira; članovi poglede ostaju u kolabilnom razumu
- Izvorni napor sprečava usvajanje; ručna preslika u slider prebacivanje restartira brzinu na standard; neuspešne članove se zamjenjuju i pratiju zahlađenje, sa povratom na službeni tok

## Brz početak

Instalirajte `dsh-think-speed` iz DSH plugin panela ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni za modele koji mogu da razmotre kako biste videli slider i red brzine; konfigurirajte Ultra veličinu/točnost u sidebar More → Grupni razgovor.
U liniji slobodne inferencije treba lokalni Bun na Windows (`~/.bun/bin/bun.exe`), bez restartiranja DSH.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava raspravljanje; lokalni Bun opcionalno za besplatan član.

## Uznake

- Izbor brzine ne šalje OpenAI service_tier (DSH adapter nema takvo polje); Super Fast ograničava alate, pa se prebaci za čitanje datoteka ili zapovijedi shella.
- Adaptiran je iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

