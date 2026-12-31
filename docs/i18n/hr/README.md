[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrola razmišljanja i brzine za DSH

Kontrole duboke razmišljanja i brzine u stilu ChatGPT ugrađene direktno u izbornik za odabir modela DeepSeek Harness. Adaptirano iz Microqian2th/dsh-codex-effort-slider (MIT), sa očuvanjem slajdera za razmišljanje i DOM mosta, a dodatno sa brzinskim nivoima koji stvarno utječu na zahtjeve te grupnim diskusijama.

## Označenja

- Slajder za razmišljanje odgovara broju razmišljanja u originalnom izborniku (reasoning.efforts count i defaultEffort); bez injekcije ako model ne podržava razmišljanje (neusmjereno odbijanje)
- Četiri stvarna brzinska nivoa: Standard, Brzo (jedan nivo manji + upozorenja o alatima), Superspredisno (najniži nivo + alati ograničeni samo na pisanje/web_search/web_fetch), Ultra (grupna diskusija)
- Od verzije v1.10 Ultra zahtjevuje grupnu diskusiju: Voditelj daje uloge → članovi odgovaraju paralelno → trenutni model sintetizira; pogledi članova ostaju u skraćenom razmišljanju
- Osnovni nivo razmišljanja sprečava rastavljanje; ručni pomeranje slajdera vraća brzinu na Standard; neuspešni članovi se zamjenjuju i praću hladnoće, s padom na originalnu struju

## Brz početak

Instalirajte `dsh-think-speed` iz panela dodataka DSH ili `dsh plugin --profile desktop add dsh-think-speed`.
Otvorite meni sa modelom koji ima mogućnost razmišljanja da biste vidjeli slajder i red za brzinu; konfigurirajte veličinu i preciznost Ultra u dijelu "Više" → "Grupni razgovor".
Slobodna linija inferencije zahtjeva lokalnu Bun na Windowsu (`~/.bun/bin/bun.exe`), bez ponovnog pokretanja DSH.

## Zahtjevi

DeepSeek Harness desktop i model koji podržava razmišljanje; lokalna Bun je opcionalna za slobodnu članstvo liniju.

## Unimka

- Izbora brzine ne šalje OpenAI service_tier (adapter DSH nema takvu polju); Super Brz ograničava alate, pa se vratite za čitanje datoteka ili izvršavanje komandi shella.
- Adaptirano s Microqian2th/dsh-codex-effort-slider (MIT).

## Licencje i krediti

[MIT](../../../LICENSE); izvorni Microqian2th/dsh-codex-effort-slider je MIT.

---

Za više detalja, snimaka zaslona i potpune dokumentacije pogledajte [Potpuni pojednostavljeni kineski README](../../../README.md)

