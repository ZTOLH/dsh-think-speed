[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrol ak vèl konsèy ak vèl pou DSH

Kontrol ak profondite ak vèl ChatGPT te genyen direk sou mòdèl pickèr DeepSeek Harness. Adapte sou Microqian2th/dsh-codex-effort-slider (MIT), kote li te genyen slider konsèy ak DOM bridge, men ajoute nivo vèl ki genyen efek sou demand ak grup diskusyon Ultra.

## Karakteristik

- Slider konsèy te mèt kote kont konsèy yo nan menu ofisyal ak count reasoning.efforts ak defaultEffort; pas injeksyon kote mòdèl pa genyen konsèy (fail-open)
- Pèmèt konsèy real: Standard, Fast (nivo konsèy mèt + mèt pou alat), Super Fast (nivo konsèy plis bas + alat limitye ak ekri/web_search/web_fetch), Ultra (diskusyon grup)
- Depi v1.10 Ultra te genyen diskusyon grup: Lead te atire rol → mèt reponnen paralèl → mòdèl akte te synthesize; vèw mèt te genyen sou konsèy kolapsable
- Nivo baze te preven ratcheting; drage manjel slider te re-ajuste vèl sou Standard; mèt ki ekip te rempòt ak trak kote koupl, ak fallback sou streem ofisyal

## Kòmanse rapid

Instale `dsh-think-speed` sou panèl plugin DSH oswa `dsh plugin --profile desktop add dsh-think-speed`.
Open mèn kote moun kapab pase konsidere pou jwenn slider ak lòt fèk; konfigure pèmi Ultra/presizyon sou bar "Pou" → "Gruyèt Dijon".
Lan fèk pou infèrans genyen Bun lokal sou Windows (`~/.bun/bin/bun.exe`), sans re-démarre DSH.

## Rechèch

DeepSeek Harness desktop ak mòd pou fè konsidere; Bun lokal se opsyonal pou lan mèn fèk.

## Nòt

- Sèl kote pou sèl fèk genyen service_tier OpenAI (mèt DSH adaptè a pa gen chak fèk); Super Fast limit lòt, dons rekonvèt pou fèk fayl ak komènd pèmèt.
- Adapté de Microqian2th/dsh-codex-effort-slider (MIT).

## Lisans & Kredi

[MIT](../../../LICENSE); mèt Microqian2th/dsh-codex-effort-slider se MIT.

---

Pou plis detay, ekran ak dokiman konplè, gade [README Chinwa Senplifye konplè](../../../README.md)

