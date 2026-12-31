[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Utemeljitev in nadzor hitrosti za DSH

Kontrolniki globine in hitrosti razmišljanja v slogu ChatGPT, vdelani neposredno v izbirnik modela DeepSeek Harness. Prirejeno iz drsnika Microqian2th/dsh-codex-effort-slider (MIT), ki ohranja svoj drsnik za sklepanje in most DOM, hkrati pa dodaja stopnje hitrosti, ki resnično spreminjajo zahteve, in skupinsko razpravo Ultra.

## Značilnosti

- Drsnik za utemeljitev zrcali razlogovanje uradnega menija. štetje naporov in defaultEffort; brez vbrizgavanja, ko modelu manjka argumentacija (odpiranje zaradi napake)
- Štiri dejanske ravni hitrosti: standardna, hitra (en napor nižji + opomniki za orodja), super hitra (najmanjši napor + orodja, omejena na pisanje/web_search/web_fetch), ultra (skupinska razprava)
- Od različice 1.10 Ultra vsiljuje skupinsko razpravo: Vodja dodeljuje vloge → člani odgovarjajo vzporedno → trenutni model sintetizira; pogledi članov ostanejo v zložljivem sklepanju
- Osnovni napor preprečuje zaskok; ročno vlečenje drsnika ponastavi hitrost na standardno; neuspeli člani so nadomeščeni in sledijo ohlajanju, z nadomestnim dostopom do uradnega toka

## Hitro začetek

Namestite `dsh-think-speed` s plošče vtičnikov DSH ali `dsh plugin --profile desktop add dsh-think-speed`.
Odprite meni modela, ki je zmožen sklepanja, da vidite drsnik in vrstico hitrosti; konfigurirajte Ultra velikost/natančnost pod stransko vrstico Več → Skupinska razprava.
Brezplačni sklepni pas potrebuje lokalni Bun v sistemu Windows (`~/.bun/bin/bun.exe`), brez ponovnega zagona DSH.

## Zahteve

Namizje DeepSeek Harness in model, ki podpira prizadevanja za razmišljanje; lokalna žemljica neobvezna za brezplačno člansko stezo.

## Opombe

- Izbira hitrosti ne pošlje OpenAI service_tier (vmesnik DSH nima takega polja); Super Fast omejuje orodja, zato preklopite nazaj za branje datotek ali ukaze lupine.
- Prirejeno po Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

