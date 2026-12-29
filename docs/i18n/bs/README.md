[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrole brzine i razmišljanja za DSH

Kontrola dubine i brzine razmišljanja u stilu ChatGPT ugrađena direktno u izbor modela DeepSeek Harness. Adaptirano iz Microqian2th/dsh-codex-effort-slider (MIT), sačuvano je razmišljanje glađe i DOM most, a dodatna su brzine koje stvarno menjaju zahtjeve plus grupni diskusiji Ultra.

## Karakteristike

- Glađa za razmišljanje odgovara broju razmišljanja u oficijelnom meniju (reasoning.efforts) i defaultEffort; bez injekcije ako model ne podržava razmišljanje (neuskladno otvorenje)
- Četiri stvarne brzine: Standardna, Brzina (jedan nivo niže + upozorenja o alatima), Superspredisna (najniži nivo + alati ograničeni samo na pisanje/web_search/web_fetch), Ultra (grupni diskusiji)
- Od verzije v1.10 Ultra zahtjeva grupni diskusiji: Voditelj dodeljuje uloge → članovi odgovaraju paralelno → trenutni model sintetizira; pogledi članova ostaju u skraćenom razmišljanju
- Osnovna snaga sprečava ratcheting; ručno pomeranje glađe vraća brzinu na Standardnu; neuspješni članovi se zamjenjuju i praću hladno, sa padom na originalni tok

## Brz početak

Instalirajte `dsh-think-speed` iz panela dodataka DSH ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvori meni sa modelom koji ima mogućnost razmišljanja da bi vidjeli slajder i red za brzinu; konfiguriši veličinu ili tačnost Ultra u dijelu "Više" → "Grupa rasprave".
Slobodna linija inferencije zahtjeva lokalnu Bun na Windowsu (`~/.bun/bin/bun.exe`), bez ponovnog pokretanja DSH.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava razmišljanje; lokalna Bun je opcionalna za slobodnu članstvo liniju.

## Uznake

- Izbora brzine ne šalje OpenAI service_tier (adapter DSH nema takvu polje); Super Brz ograničava alate, pa se vratite za čitanje datoteka ili izvršavanje komandi shell-a.
- Adaptirano iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); izvorna verzija Microqian2th/dsh-codex-effort-slider je pod MIT licencom.

---

Za više detalja, snimaka ekrana i kompletnu dokumentaciju pogledajte [Cjelokupna pojednostavljena kineska README](../../../README.md)

