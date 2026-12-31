[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razumenje in nadzor hitrosti za DSH

Kontroli globine in hitrosti v ChatGPT-u so neposredno vgrajeni v izbiralnik modela DeepSeek Harness.

## Značilnosti

- Pritiskač razločitve odraža razločevanje uradnega menija.Spremnje se štejejo in neustane
- Štiri realne hitrostne ravni: Standard, Fast (en napor manj + pripomočki na orodje), Super Fast (najmanjši napor + orodja omejeni za pisanje/web_search/web_fetch), Ultra (grupna razprava)
- Odkar v 1.10 Ultra uveljavlja skupinsko razpravo: vodilni dodeli vloge → člani odgovarjajo vzporedno → sedanji model sintetizira; članovi pogledi ostanejo v zložljivo razlogi
- Izhodišče je v skladu z odstavkom 1 (d) člena 2 Uredbe (EU) št. 1303/2013.

## Hitro začetek

Vstavite `dsh-think-speed` iz plošče vklopnikov DSH ali `dsh plugin --profile desktop add dsh-think-speed`.
Odpri menije modelov, ki omogočajo razlago, da si ogledate slezalnik in vrstica hitrosti; nastavite ultra velikost/precision v stranski vrstici Več → Skupinska pogovor.
V okviru prostosti za inferenco je potrebno lokalno Bun na Windows (`~/.bun/bin/bun.exe`), brez ponovne zagon DSH.

## Zahteve

DeepSeek Harness namizni računalnik in model, ki podpira razloge; lokalna Bun je opcionalna za brezplačno pot članov.

## Opombe

- Izbira hitrosti ne pošilja OpenAI service_tier (adapter DSH nima takšnega polja); Super Fast omejuje orodje, zato se za branje datoteke ali zapovedi shella vrnite nazaj.
- Prilagodili so ga iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); na vzhodni Microqian2th/dsh-codex-up-slide je MIT.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

