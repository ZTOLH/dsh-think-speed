[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Razioning & Speed Controls for DSH

ChatGPT stiliaus mąstymo gilumo ir greičio valdymo įtaisas tiesiogiai įsisavinamas DeepSeek Harness modelio rinkikloje. Priimtas iš Microqian2th / dsh-codex-effort-slider (MIT), išlaikant savo motyvavimo sleidyklą ir DOM tiltą, pridedant greitį lygius, kurie tikrai keičia prašymus bei Ultra grupės diskusiją.

## Įvairūs požymiai

- Racionaliai skirstymas atspindi oficialią meniu.Prašymai skaičiuojami ir nenurodomi
- Keturi realaus greičio lygiai: standartinis, greitas (vienas pastangas mažesnis + įrankių priminimas), super greitas (mažiausias pastangas + įrankai apriboti rašyti/verbalą_rašo/verbalį_rinkti), Ultra (grupinės diskusijos)
- Nuo V1.10 Ultra priverčia grupę diskusijas: vadovas priskiria vaidmenis → nariai atsakys lygiagrečiai → dabartinis modelis sintezuoja; narių požiūris lieka supjaustamu mąstymu
- Iš pradžių bandymas neleidžia užpildyti; rankinis sleidinio skydiklio nuleido greitį į standartą; nesėkmingos dalys pakeičiamos ir atšaldomos, o atgal į oficialią srautą

## Greitas pradžia

Įmontuokite `dsh-think-speed` iš DSH jungiklio plokštelės arba `dsh plugin --profile desktop add dsh-think-speed`.
Atverti modelį, kuris gali pagrįsti minėją, kad pamatytumėte sleidininko ir greičio eilutę; konfigūruoti Ultra dydį/ tikslumą pusbalkoje Daugiau → Grupės diskusija.
Laisvai išvados spindulį reikia vietinės Bun Windows (`~/.bun/bin/bun.exe`), be atnaujinimo DSH.

## Reikalavimas

DeepSeek Harness kompiuteris ir modelis, palaikanti mąstymo pastangas; vietinė Bun pasirinktinai nemokamai narys.

## Pastabos

- Greitis pasirinkimas ne siunčia OpenAI service_tier (DSH adapteris neturi tokio laukio); Super Fast riboja įrankius, todėl persikeiskite atgal, kad galėtumėte skaityti failus ar sekti komandomis.
- Pritrūkstas iš Microqian2th/dsh-codex-effort-slider (MIT).

## Licencijos ir kreditai

[MIT](../../../LICENSE); į priekį iškyla Mikroqian2th/dsh-codex-effort-slider yra MIT.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

