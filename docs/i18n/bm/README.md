[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Hakilila-jɔ-cogo & Teliya kɔlɔsili DSH kama

ChatGPT-style hakili donni kɔsɔbɛ ani teliya ɲɛnɛbɔli min dilanna DeepSeek Harness model picker la. A bɔra Microqian2th/dsh-codex-effort-slider (MIT) na, a bɛ a ka miirili slider ni DOM sira mara k'a sɔrɔ ka teliya hakɛ fara o kan min bɛ deliliw yɛlɛma ka fara Ultra jɛkulu kumaɲɔgɔnya kan.

## Fɛɛrɛw

- Dalili yelema bɛ jabarani menu ka daliluw jira.efforts count and defaultEffort; injection tɛ kɛ ni model la balili ye (fail-open)
- Kɔnɔboli hakɛ yɛrɛ ye naani ye: Standard, Fast (baara kelen dɔgɔya + baarakɛminɛn hakili jigin), Super Fast (baarakɛminɛn dɔgɔya + baara minɛnw dantigɛlen sɛbɛnni/web_search/web_fetch ma), Ultra (jɛkulu ka baro)
- Kabini v1.10 Ultra bɛ jɛkulu ka kuma sigi sen kan: Ɲɛmɔgɔ bɛ jɔyɔrɔw di → tɔndenw bɛ jaabiw di ɲɔgɔn fɛ → sisan model bɛ kɛ; tɔndenw hakilina bɛ to hakilijagabɔ la
- Baseline effort bé ratcheting bali; manuel slider drag bé vitesse laissé Standard; membrew técé ka remplacé ani cooldown-track, ni fallback ka ké officiel stream

## Aw bɛ aw ka baara daminɛ joona

`dsh-think-speed` sigi ka bɔ DSH plugin panel la walima `dsh plugin --profile desktop add dsh-think-speed`.
I bɛ modèle miniw dayɛlɛ ka slider ni vitesse filɛli kɛ; Ultra size/precision sigi kɛrɛfɛ bar la More → Group Discussion.
Sigiyɔrɔ t'a laɲini ka Bun sigi Windows kan (`~/.bun/bin/bun.exe`), ka sɔrɔ ka DSH labɔli daminɛ kokura.

## Kanw ni kanw

DeepSeek Harness baara kɛyɔrɔ ani model min bɛ hakilila dɛmɛ; Bun sigida la sugandili ye forobaciyɛn bilali kama.

## Fɛɛrɛ min bɛ fɔ

- Speed selection tɛ OpenAI service_tier ci (DSH adaptɛri tɛ nin yɔrɔ in na); Super Fast bɛ baara kɛ ni fɛɛrɛw ye, o kama aw bɛ segin kɔ fɛ ka se ka filiyɔrɔ kalan walima ka se ka shell kumandɔw kɛ.
- A tara ka bɔ Microqian2th/dsh-codex-effort-slider (MIT) la.

## Lisiɛnsi ni juruw

[MIT]{LICENSE}); san fɛ Microqian2th/dsh-codex-effort-slider ye MIT ye.

---

Walasa ka kunnafoni wɛrɛw sɔrɔ, screenshots ani sɛbɛn ɲɛ K'a lajɛ [Kɛnɛya kalancogo nɔgɔman](../../../README.md)

