[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Nastavitve razmišljanja in hitrosti za DSH

Nastavitve globine in hitrosti razmišljanja v stilu ChatGPT vključene neposredno v izbor modela DeepSeek Harness. Povezana s Microqian2th/dsh-codex-effort-slider (MIT), ohranja razmišljanje glasovnika in DOM vezavo, vendar dodaja ravni hitrosti, ki resno spremembo zahtevev, ter skupino Ultra za razpravo.

## Značilnosti

- Glavni glasovnik razmišljanja sledi številu razmišljanja v oficialnem meniju (reasoning.efforts) in defaultEffort; ne vstavlja, če model ne podpira razmišljanja (neuspešno odprto).
- Četrti resni ravni hitrosti: Standard, Hitro (en krat višji nivo + opombe o orodjih), Super Hitro (najnižji nivo + orodja omejena na pisati/web_search/web_fetch), Ultra (skupna razprava).
- Od v1.10 je Ultra zahteval skupno razpravo: Vodilni določi vsebine → članovi odgovarjajo paralelno → trenutni model združuje; pogledi članov ostanejo v zaviranih razmišljanjih.
- Osnovni nivo razmišljanja preprečuje napredovanje; ročno premikanje glasovnika ponovno nastavi hitrost na Standard; neuspešni članovi so zamenjani in sledijo vremenskih intervalov, s prednostjo priključenega tokovnega protoka.

## Hitro začetek

Namestite `dsh-think-speed` iz panela dodatkov DSH ali `dsh plugin --profile desktop add dsh-think-speed`.
Odpri meni z modelom, ki ima sposobnost razmišljanja, da vidite glavni glasnik in vrstico hitrosti; nastavite velikost/preciznost Ultra v meniju "Povezava → Skupina razmišljanja".
Bezplačna pot za razmišljanje zahteva lokalno Bun na Windowsu (`~/.bun/bin/bun.exe`), brez ponovnega starta DSH.

## Zahteve

DeepSeek Harness za računalnik in model, ki podpira razmišljanje; lokalni Bun je nepotreben za pot bezplačne članstva.

## Opombe

- Izbor hitrosti ne pošilja OpenAI service_tier (adapter DSH ne ima takve polje); Super Fast omejuje orodja, zato se vrnite za branje datotek ali izvedbe komand.
- Pridobljeno iz Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca in krediti

[MIT](../../../LICENSE); izvorno Microqian2th/dsh-codex-effort-slider je pod MIT licenco.

---

Za več podrobnosti, zaslone in celotno dokumentacijo glejte [Celotna preprosta kitajska README](../../../README.md)

