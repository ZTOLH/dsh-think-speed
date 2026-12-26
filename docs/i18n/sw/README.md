[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Udhibiti wa Reasoning na Kasi kwa DSH

Udhibiti wa kina cha kufikiri na kasi wa mtindo wa ChatGPT uliowekwa moja kwa moja kwenye kichagua modeli cha DeepSeek Harness. Imebadilishwa kutoka Microqian2th/dsh-codex-effort-slider (MIT), ikihifadhi kitelezi cha reasoning na daraja la DOM, na kuongeza viwango vya kasi vinavyobadilisha maombi halisi pamoja na majadiliano ya kikundi ya Ultra.

## Vipengele Vikuu

- Kitelezi cha reasoning huakisi idadi ya reasoning.efforts na defaultEffort ya menyu rasmi; hakuna kuingiza ikiwa modeli haina reasoning (fail-open)
- Viwango vinne halisi vya kasi: Standard, Fast (effort moja chini + vikumbusho vya zana), Super Fast (effort ya chini kabisa + zana zikizuiwa write/web_search/web_fetch), Ultra (majadiliano ya kikundi)
- Toka v1.10 Ultra hulazimisha majadiliano ya kikundi: Lead hugawa majukumu → wanachama hujibu kwa wakati mmoja → modeli ya sasa huunganisha; maoni ya wanachama hubaki kwenye reasoning inayoweza kukunjwa
- Effort ya msingi huzuia kuongezeka taratibu; kuvuta kitelezi mwenyewe hurudisha kasi kwenye Standard; wanachama walioshindwa hubadilishwa na muda wa kupoa hufuatiliwa, pamoja na kurudi kwenye mtiririko rasmi

## Kuanza Haraka

Sakinisha `dsh-think-speed` kutoka paneli ya programu-jalizi ya DSH au endesha `dsh plugin --profile desktop add dsh-think-speed`.
Fungua menyu ya modeli yenye reasoning kuona kitelezi na safu ya kasi; weka idadi/usahihi wa Ultra kwenye upande wa More → Group Discussion.
Njia ya ufikiaji bure inahitaji Bun ya ndani kwenye Windows (`~/.bun/bin/bun.exe`), bila kuanzisha DSH upya.

## Mahitaji ya Mfumo

DeepSeek Harness ya kompyuta na modeli inayosaidia reasoning efforts; Bun ya ndani kwa hiari kwa njia ya wanachama bure.

## Maelezo

- Uchaguzi wa kasi hautumi OpenAI service_tier (adapta ya DSH haina sehemu hiyo); Super Fast huzuia zana, hivyo rudi nyuma unaposoma faili au kutumia amri za shell.
- Imebadilishwa kutoka Microqian2th/dsh-codex-effort-slider (MIT).

## Leseni na Shukrani

[MIT](../../../LICENSE); chanzo cha Microqian2th/dsh-codex-effort-slider ni MIT.

---

Kwa maelezo yote, picha za skrini na maelezo ya kiufundi, angalia [Nyaraka kamili kwa Kichina](../../../README.md)

