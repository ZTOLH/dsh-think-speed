[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ DSH motyvacija ir greičio valdymo įtaisai

"ChatGPT" stiliaus mąstymo gilumo ir greičio valdymo funkcijos, įterptos tiesiai į "DeepSeek Harness" modelio parinktuvą. Pritaikyta iš "Microqian2th/dsh-codex-effort-slider" (MIT), išlaikant savo motyvavimo slydiklį ir DOM tiltą, o pridedant greičio lygius, kurie tikrai keičia prašymus ir Ultra grupės diskusijas.

## Įvairūs požymiai

- Priežastų slydiklis atspindi oficialų meniu argumentus. pastangų skaičiavimas ir numatytas Effort; injekcija netaikoma, kai modeliui trūksta argumentų (nesėkmingai atidarytas)
- Keturi realių greičio lygiai: standartinis, greitas (viena pastanga mažesnė + įrankių priminimas), super greitas (mažiausia pastanga + įrankiai apriboti rašyti / web_search / web_fetch), Ultra (grupinė diskusija)
- Nuo v1.10 "Ultra" priverčia grupinę diskusiją: vadovas paskiria vaidmenis → nariai atsako lygiagrečiai → dabartinis modelis sintezuoja; narių nuomonės lieka susiklosčiamu pagrindu
- Pradinė jėga užkerta kelio kelią; rankinis slenksčio tempas pakeičia greitį į standartinį; pažeisti elementai yra pakeičiami ir atšaldomi, su atsarginėmis priemonėmis į oficialų srautą

## Greitas pradžia

Įdiegti `dsh-think-speed` iš DSH priedų skydo arba `dsh plugin --profile desktop add dsh-think-speed`.
Atidarykite modelių meniu, kad pamatytumėte slenkstinį ir greičio eilutę; konfigūruokite Ultra dydį / tikslumą šoninėje juostoje Daugiau → Grupės diskusija.
Laisvai išvados kelio reikia vietos Bun Windows (`~/.bun/bin/bun.exe`), be iš naujo paleisti DSH.

## Reikalavimas

"DeepSeek Harness" darbalaukis ir modelis, padedantis motyvacijos pastangoms; vietinis "Bun" pasirinktinis nemokamai narėms.

## Pastabos

- Greitumo pasirinkimas nesiunčia OpenAI service_tier (DSH adapteriui tokio lauko nėra); "Super Fast" riboja įrankius, todėl perjunkite atgal failų skaitymo ar apvalkos komandoms.
- Pritaikyta iš Microqian2th/dsh-codex-effort-slider (MIT).

## Licencijos ir kreditai

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider yra MIT.

---

Daugiau informacijos, ekrano nuotraukų ir išsamios dokumentacijos galima rasti [Visas paprastesnis kinų kalbos skaitymas](../../../README.md)

