[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Minties ir greičio valdymas DSH

ChatGPT stilis minties dydžio ir greičio valdymas įterptas tiesiai į DeepSeek Harness modelių pasirinkimo meniu. Adaptuota iš Microqian2th/dsh-codex-effort-slider (MIT), išsaugojus minties slidinį ir DOM prieką, pridėjus greičio lygius, kurie tiesiogiai keičia prašymus, ir Ultra grupės diskusijas.

## Įvairūs požymiai

- Minties slidinys atitinka oficialaus meniu minties.efforts skaičių ir defaultEffort; nesikreipia, kai modelis nepalaiko minties (pradžioje atidaro)
- Keturi realūs greičio lygiai: Standartas, Greitas (vienu efektu mažesnis + įrankių pranešimai), Per greitas (nepakankamas efektas + įrankiai išliečiami išrašymui/web_search/web_fetch), Ultra (grupės diskusija)
- Nuo v1.10 Ultra įgyvendina grupės diskusiją: vadovas priskiria vaidmenis → nariai atsako paraleliai → dabartinis modelis susidaro; narių žiūrėjimo vietos lika kollapsedžio minties
- Pagrindinis efektas išvengia per daug veiksmų; rankiniu slidinio paskirstymu greičio grąžina į Standartą; nepavykusių narių keičia ir seka atsargą, su atgalinės eilės pakeitimais į oficialią srovę

## Greitas pradžia

Instaliuok `dsh-think-speed` iš DSH plugin panelio arba `dsh plugin --profile desktop add dsh-think-speed`.
Atidaryk modelio meniu, kuris turi galimybę įsivaizduoti, ir nustatyk Ultra dydį/precizumą per „Daugiau“ → „Grupės diskusija“.
„Nefrakcijos inferencijos kanalas“ reikalauja lokalio Bun (`~/.bun/bin/bun.exe`) Windows eilėje, be DSH paleidimo atnaujinimo.

## Reikalavimas

DeepSeek Harness desktop ir modelis, kuris palaiko įsivaizduojamą veiklą; lokalus Bun yra opcijos nesvarbu nesvarbu „Nefrakcijos narių kanale“.

## Pastabos

- Greičio pasirinkimas ne siunčia OpenAI service_tier (DSH adapteris neturi tokio laukelio); „Perkūnus greitas“ apriboja įrankius, todėl grįžk į ankstesnę versiją, jei reikia failų skaitymo ar šešėlio komandų.
- Adaptuota iš Microqian2th/dsh-codex-effort-slider (MIT).

## Licencijos ir kreditai

[MIT](../../../LICENSE); viršutinė versija Microqian2th/dsh-codex-effort-slider yra MIT.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

