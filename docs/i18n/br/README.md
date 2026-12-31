[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Poentoù ha kontrolloù tizh evit DSH

Kontrolloù donder ha tizh soñjal e doare ChatGPT enkorfet war-eeun e-barzh dibaber patromoù DeepSeek Harness. Adaozet diwar Microqian2th/dsh-codex-effort-slider (MIT), o terc'hel e gliser poellek hag e bont DOM en ur ouzhpennañ liveoù tizh a cheñch ar goulennoù e gwirionez hag ivez an eskemmoù strollad Ultra.

## Perzhioù

- Ar gliser poellek a ziskouez poell ofisiel al lañser.niver strivoù ha striv dre ziouer; ensinkladenn ebet pa n'eus ket a reizhadur gant ar patrom (fail-open)
- Pevar live tizh gwirion: Standard, Buan (ur striv izeloc'h + soñjoù ostilhoù), Super Buan (striv izelañ + ostilhoù bevennet da skrivañ/klask_web/degas_web), Ultra (eskemm e strollad)
- Abaoe v1.10 Ultra a laka da dalvezout an eskemmoù stroll: ar penn a ro rolloù → an izili a respont en un doare paralel → ar patrom bremañ a sintezenn; gweloù an izili a chom e-barzh ar poelladennoù pleustrek
- Ar strivoù diazez a vir ouzh ar ratchetañ; riklañ dre zorn a adlaka an tizh da Standard; erlec'hiet ha heuliet e vez an izili c'hwitet, gant un distro d'ar red ofisiel

## Loc' hañ buan

Staliañ `dsh-think-speed` diwar ar banell enlugellad DSH pe `dsh plugin --profile desktop add dsh-think-speed`.
Digeriñ ur meni patrom gouest da brederiañ evit gwelet ar renkennad gliser hag an tizh; kefluniañ ar ment/ar resisted Ultra dindan ar varrenn gostez Muioc'h → Kaozeadennoù strollad.
Ezhomm en deus ar stlennvon dieubiñ frank eus ar Bun lec'hel war Windows (`~/.bun/bin/bun.exe`), hep adloc'hañ DSH.

## Reoù ret

Burev DeepSeek Harness hag ur patrom a skoazell ar strivoù poellek; Bun lec'hel dibar evit an hent izili digoust.

## Notenn

- Dibab tizh ne gas ket live_servij OpenAI (n'eus ket eus ar vaezienn-se gant an adaozer DSH); Super Fast a strisha an ostilhoù, neuze distreiñ evit lenn restroù pe urzhioù shell.
- Tennet eus Microqian2th/dsh-codex-effort-slider (MIT).

## Aotre & titouroù

[MIT](../../../LICENSE); a-us da Microqian2th/dsh-codex-effort-slider eo MIT.

---

Evit muioc'h a munudoù, skramm-lastez ha teuliadur leun, gwelit ar [README Sinaek eeunaet](../../../README.md)

