[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Nuŋububu Kple Ʋu ƒe Kɔmpiutawo na DSH

ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Etrɔ tso Microqian2th/dsh-codex-effort-slider (MIT), eye eƒe reasoning slider kple DOM bridge kpɔtɔ li, evɔ tsɔtsimɔ ƒe towo si trɔa nyawo ŋutɔŋutɔ kpakple Ultra ƒuƒoƒo me dzeɖoɖo hã le eme.

## Nɔnɔmeawo

- Nuŋububu ƒe ʋuʋu le nuŋububu si le menu la me. agbagbadzedzewo xlẽna eye woɖenɛ koŋEffect; wometsɔa nuŋɔŋlɔa dea eme ne nuŋububua mele nɔnɔmetata me o (fail-open)
- Nudzɔdzɔ ene li: Standard, Fast (dada ɖeka dzi kpɔtɔ + dɔwɔnu ƒe ŋkuɖodzinyawo), Super Fast (dadaa dzi ɖe kpɔtɔ + dɔwɔnuwo ƒe ŋɔŋlɔ/web_search/web_fetch), Ultra (ha me dzeɖoɖo)
- Tso esime v1.10 Ultra te gbe ɖe ƒuƒoƒo me numedzodzro dzi: Kplɔla dea dɔwo asi na → hameviwo ɖoa nya ŋu le ɖekawɔwɔ me → Egbegbe model synthesizes; hameviwo ƒe nukpɔsusuwo nɔa nuŋububu si woate ŋu atrɔ asi le me
- Kpekpeme si le teƒeteƒewo xea mɔ na tsotso; asiɖenu ƒe ʋeʋẽ nana wotrɔna zua Standard; woɖɔa akpa siwo gblẽ la ɖo eye wodzea mɔ to cooldown dzi, eye wogbugbɔna yia ɖoɖo si li la dzi

## Dze egɔme kaba

Dzra `dsh-think-speed` ɖo tso DSH plugin panel alo `dsh plugin --profile desktop add dsh-think-speed`.
Ʋu nuŋububu ƒe ɖoɖowɔɖi si le mɔ̃a dzi be nàkpɔ slider kple speed row; ɖo Ultra size/precision ɖe akpa dzi More → Group Discussion.
Free inference lane hiã local Bun le Windows dzi (`~/.bun/bin/bun.exe`), eye mehiã be woaɖo DSH gɔme o.

## Ele be woawɔ nu

DeepSeek Harness dɔwɔƒegã kple model si kpe ɖe tamebubu ƒe agbagbadzedzewo ŋu; Local Bun le tiatiawɔƒe hena hadomevi siwo le ablɔɖe me.

## Ŋɔŋlɔwo

- Speed tiatia meɖoa OpenAI service_tier o (DSH adapter la mele teƒe sia o); Super Fast xea mɔ na dɔwɔnuwo, eyata trɔ yi megbe le file xexlẽ alo shell ƒe sededewo ŋu.
- Etrɔ tso Microqian2th/dsh-codex-effort-slider (MIT) me.

## Mɔɖeɖe & Gaɖenɔnɔ

[MIT](../../../LICENSE); si tso Microqian2th/dsh-codex-effort-slider gbɔ la nye MIT.

---

Ne èdi numeɖeɖe bubuwo, screenshots kple agbalẽ bliboa la, kpɔ [Kpeɖodzi si me nyawo le bɔbɔe wu](../../../README.md)

