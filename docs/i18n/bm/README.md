[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-style hakilila donni kɔsɔbɛ ani a teliyala min bɛ bila DeepSeek Harness model picker kɔnɔ. A bɔra Microqian2th/dsh-codex-effort-slider (MIT) la, ka a ka miirili slider ni DOM bridge to yen ka teliya hakɛw fara o kan minnu bɛ deliliw yɛlɛma kosɛbɛ ka fara Ultra jɛkulu kumaɲɔgɔnya kan.

## Fɛɛrɛw

- Hakililabana slider bɛ jateminɛ kɛ ni menu ka hakilila ye.efforts count and defaultEffort; injection tɛ kɛ ni model la hakilina ma sɔrɔ (fail-open)
- Teliya hakɛ naani bɛ yen: Standard, Fast (baara kelen dɔgɔya + baarakɛminɛn hakili jigin), Super Fast (baarakɛminɛn dɔgɔya + baara minɛnw dantigɛlen don sɛbɛnni/web_search/web_fetch ma), Ultra (jɛkulu ka baro)
- Kabini v1.10 Ultra bɛ jɛkulu ka baro sigi sen kan: Ɲɛmɔgɔ bɛ jɔyɔrɔw di → tɔndenw bɛ jaabi ɲɔgɔn fɛ → sisan modɛli bɛ lajɛ; tɔndenw ka hakilina bɛ to hakilijagabɔ la
- Baseline effort bɛ ratcheting bali; manual slider drag bɛ vitesse segin ka kɛ Standard ye; fan tɔrɔlenw bɛ nɔnabila ani cooldown-tracked, ni fallback ka kɛ officiel stream ye

## Aw bɛ aw ka baara daminɛ joona

`dsh-think-speed` sigi ka bɔ DSH plugin paneli la walima `dsh plugin --profile desktop add dsh-think-speed`.
I ka modèle miniw kônô, i na slider ni vitès tchogow sôrô; i na Ultra size/precision gnini sidebar la More → Group discussion.
Sigiyɔrɔ t'a laɲini ka Bun sigi Windows kan (`~/.bun/bin/bun.exe`), ka sɔrɔ DSH ma daminɛ kokura.

## Kanw ni kanw

DeepSeek Harness baara kɛyɔrɔ ani misali min bɛ hakilila dɛmɛ; Bun sigida la o ye sugandili ye forobaciyɛn ma.

## Fɛɛrɛ min bɛ fɔ

- Speed selection tɛ OpenAI service_tier ci (DSH adaptɛri tɛ nin yɔrɔ in na); Super Fast bɛ baarakɛminɛnw bali, o kama yɛlɛma kɔfɛ ni i b'a fɛ ka file kalan walima shell commands.
- A tara ka bɔ Microqian2th/dsh-codex-effort-slider (MIT) la.

## Lisiɛnsi ni juruw

[MIT](../../../LICENSE); sanfɛ Microqian2th/dsh-codex-effort-slider ye MIT ye.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

