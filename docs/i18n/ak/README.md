[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls ma DSH

ChatGPT-style thinking depth ne speed controls a wɔde ahyɛ DeepSeek Harness model picker no mu tẽẽ. Ɛfiri Microqian2th/dsh-codex-effort-slider (MIT) so, na ɛkura ne reasoning slider ne DOM bridge bere a ɔde speed levels ka ho a ɛsakyera asrɛdeɛ ankasa ɛne Ultra kuw nkɔmmɔbɔ.

## Nneɛma a ɛwɔ hɔ

- Reasoning slider mirrors the official menu's reasoning.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Nnan a ɛyɛ den ankasa: Standard, Fast (ɔdwuma biako a ɛboro so + nnwinnade ho nkae), Super Fast (nsaano adwuma a ɛnso) + nnwinnan a wɔde kyerɛw/web_search/web_fetch), Ultra (kuw mu nsusuwho)
- Efi v1.10 no, Ultra hyɛ kuw mu nsusuwso ho: Ɔkannifo de asɛyɛde ma → emu nnipa nyinaa bua wɔ mmirikatene mu → ɛnnɛ yi gyinapɛn yɛ pɛ; emu nnipa adwene gyina hɔ ma ntease a wotumi twe
- Baseline effort prevents ratcheting; manual slider drag resets speed to Standard; failed members are substituted and cooldown-tracked, with fallback to the official stream

## Ahyɛase a Ɛtwa Ntɛm

Fa `dsh-think-speed` firi DSH plugin panel anaa `dsh plugin --profile desktop add dsh-think-speed`.
Bue mfoni a wotumi susuw nsɛm ho menu na hu slider ne speed row no; twe Ultra size/precision wɔ sidebar hɔ More → Group Discussion.
Free inference lane hia local Bun wɔ Windows (`~/.bun/bin/bun.exe`), a ɛnni sɛ w'asan ahyɛ DSH ase bio.

## Nsεm a wɔde di dwuma

DeepSeek Harness kɔmputa dwumadibea ne mfoni a ɛboa adwempa mu mmɔdenbɔ; Local Bun yɛ nea wɔpaw ma wɔn a wɔn ani gye ho.

## Nkrataa ahodoɔ a etwa sɛ yɛhyehyɛ

- Speed selection ɛnsoma OpenAI service_tier (DSH adapter no nni afedie a ɛtete saa); Super Fast hyɛ nnwinnade so, enti sesa kɔ akyi ma file reads anaa shell commands.
- Yԑde ato Microqian2th/dsh-codex-effort-slider (MIT) so.

## Adwumayɛ ho agyinatuo ne nkontaabu

[MIT](../../../LICENSE); wɔ soro hɔ no, Microqian2th/dsh-codex-effort-slider yɛ MIT.

---

Sɛ wopɛ nsɛm pii a ɛfa screenshots ne documentation nyinaa ho a, hwɛ [Chinafo Akenkan a Wɔahyɛ no Fɛ](../../../README.md)

