[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Stýringar um reikning og hæð fyrir DSH

Stýringar um hlutfall reikningar og hæð í DeepSeek Harness málhlaupi. Ákvarðað af Microqian2th/dsh-codex-effort-slider (MIT), við hafa beinuð reikningaslidur og DOM bridge, en við hefðum hæðar niv á reikningum sem verða reikningar samt Ultra gruppáttur.

## Líkleikar

- Slidur reikningar lýsir tölunni í ofanlegu menynum reikning.efforts og defaultEffort; ekki innsláður ef mál er ekki með reikning (fjallar).
- Fyrir fyrsta hæð: Standard, Hægt (eitt reikning færð í ofan + notkun af vefþingum), Super Hægt (lægsta reikning + vefþingar eins og skrifa/vefleita/vefþing), Ultra (gruppáttur)
- Eftir v1.10 er Ultra ákvarðað fyrir gruppáttur: Lead setur náðar → aðrar svara í samhengi → núverandi mál skilgreinir; sýnir aðrar hafa í kollapíða reikning
- Grundlæt reikningar undirhverða; mannslík fyrir slidur reikningar setur hæð til Standard; mislykjaðar eru skiptar og hafa kallaðu, með hæð til ofanlega stríma

## Hraða byrjun

Setja upp `dsh-think-speed` frá DSH plugin paneli eða `dsh plugin --profile desktop add dsh-think-speed`.
Opna modelamenu sem er skilningar fyrir reiknirit og hæð; stilla stærð/ýska á Ultra undir "More" → "Group Discussion".
Freeteiknið reiknirit verður að vera með lokál Bun á Windows (`~/.bun/bin/bun.exe`), án þess að keyra DSH aftur.

## Þörf

DeepSeek Harness desktop og model sem stýrir reiknirit; lokál Bun er vald fyrir frettarhóp.

## Viðskiptablaði

- Hæðveldið sendur ekki OpenAI service_tier (DSH adapterin hefur ekki það fylk) – Super Fast greina verkefni, svo skiptu til baka fyrir lesun á skjá og shell komandi.
- Aðast frá Microqian2th/dsh-codex-effort-slider (MIT).

## Leyfingar og lán

[MIT](../../../LICENSE); upplýsingarfrá Microqian2th/dsh-codex-effort-slider er MIT.

---

Til að fá nánari upplýsingar, skjáskot og fullri heimildir sjá [Fullur einfaldur kínverski README](../../../README.md)

