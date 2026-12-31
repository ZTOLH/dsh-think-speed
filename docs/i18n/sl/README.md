[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razumevanje in krmiljenje hitrosti za DSH

Poglavitne globine razmišljanja in hitrosti v stilu ChatGPT, nameščene neposredno v DeepSeek Harness modelni izbiralnik.

## Značilnosti

- Vklopnik razlogi odseva razloge uradnega menija. prizadevanja štejejo in privzeto prizadevanje; ni vbrizgavanja, če model nima utemeljitve (neodprto)
- Štirje realni nivoji hitrosti: Standard, Fast (en napor manj + opomniki orodja), Super Fast (najmanjši napor + orodja omejena na pisanje/web_search/web_fetch), Ultra (skupinska razprava)
- Od različice 1.10 Ultra uveljavlja skupinsko razpravo: vodja dodeli vloge → člani odgovarjajo vzporedno → trenutni model sintetizira; pogledi članov ostanejo v sklopljivem razmišljanju
- Izhodiščna moč preprečuje krčenje; ročna drsnost drsnika ponovno nastavi hitrost na standardno; okvarjeni elementi se zamenjajo in sledijo za hlajenje, s pripravo na uradni tok

## Hitro začetek

Namestite `dsh-think-speed` iz plošče dodatkov DSH ali `dsh plugin --profile desktop add dsh-think-speed`.
Odprite meni modela, ki je sposoben razmišljanja, da si ogledate drsnik in vrstico hitrosti; nastavite Ultra velikost / natančnost v stranski vrstici Več → Skupinska razprava.
Brezplačna inferenca potrebuje lokalno Bun na Windows (`~/.bun/bin/bun.exe`), brez ponovne zagona DSH.

## Zahteve

DeepSeek Harness namizje in model, ki podpira prizadevanja za razmišljanje; lokalni Bun izbirno za brezplačno člansko stezo.

## Opombe

- Izbira hitrosti ne pošlje OpenAI service_tier (DSH adapter nima takega polja); Super Fast omejuje orodja, zato preklopite nazaj za branje datotek ali ukaze lupine.
- Prilagoditev iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider je MIT.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

