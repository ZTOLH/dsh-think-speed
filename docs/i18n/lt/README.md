[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed – DSH samprotavimo ir greičio valdikliai

ChatGPT stiliaus mąstymo gylio ir greičio valdikliai, įterpti tiesiai į „DeepSeek Harness“ modelių rinkiklį. Pritaikytas iš Microqian2th/dsh-codex-effort-slider (MIT), išlaikant savo argumentavimo slankiklį ir DOM tiltą, kartu pridedant greičio lygius, kurie iš tikrųjų keičia užklausas ir Ultra grupės diskusiją.

## Įvairūs požymiai

- Samprotavimo slankiklis atspindi oficialų meniu argumentavimą. pastangų skaičius ir numatytasisPastangos; nėra įpurškimo, kai modelyje trūksta motyvų (atsidaryti gedimo)
- Keturi realūs greičio lygiai: standartinis, greitas (viena pastanga mažiau + įrankių priminimai), ypač greitas (mažiausios pastangos + įrankiai, skirti rašyti / web_search / web_fetch), ypač (grupinė diskusija)
- Kadangi v1.10 Ultra įgyvendina grupės diskusiją: Vadovas priskiria vaidmenis → nariai atsako lygiagrečiai → dabartinis modelis sintezuoja; narių nuomonės lieka sutraukiamuose samprotavimuose
- Pradinės pastangos apsaugo nuo reketavimo; rankinis slankiklio tempimas atstato greitį į standartinį; Nepavykę nariai pakeičiami ir stebimi atšaukti, grįžtant prie oficialaus srauto

## Greitas pradžia

Įdiekite `dsh-think-speed` iš DSH papildinių skydelio arba `dsh plugin --profile desktop add dsh-think-speed`.
Atidarykite samprotavimo modelio meniu, kad pamatytumėte slankiklį ir greičio eilutę; sukonfigūruokite Ultra dydį / tikslumą šoninėje juostoje Daugiau → Grupinė diskusija.
Nemokamai išvadų juostai reikia vietinio „Bun“ sistemoje „Windows“ (`~/.bun/bin/bun.exe`), nepaleidžiant DSH iš naujo.

## Reikalavimas

DeepSeek Harness darbalaukis ir modelis, palaikantis samprotavimo pastangas; vietinė bandelė neprivaloma nemokama nario juosta.

## Pastabos

- Greičio pasirinkimas nesiunčia OpenAI service_tier (DSH adapteris tokio lauko neturi); „Super Fast“ apriboja įrankius, todėl perjunkite atgal, norėdami nuskaityti failus arba atlikti apvalkalo komandas.
- Adaptuota iš Microqian2th/dsh-codex-effort-slider (MIT).

## Licencijos ir kreditai

[MIT](../../../LICENSE); prieš srovę Microqian2th/dsh-codex-effort-slider yra MIT.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

