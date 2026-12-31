[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# i-dsh-think-speed — Ukubonisana & Izilawuli Zesivinini ze-DSH

I-ChatGPT-style yokucabanga ukujula nokulawula isivinini okufakwe ngqo kumkhethi wemodeli ye-DeepSeek Harness. Yamukelwe kusuka ku-Microqian2th / dsh-codex-effort-slider (MIT), igcina isilayida sayo sokucabanga kanye nebhuloho le-DOM ngenkathi ingeza amazinga wejubane aguqula ngempela izicelo kanye nengxoxo yeqembu le-Ultra.

## Izici

- Isilayida sokucabanga sibonisa ukucabanga kwemenyu esemthethweni. imizamo ibalwa futhi i-defaultEffort; akukho injection lapho imodeli ingenakho ukucabanga (ukwehluleka okuvulekile)
- Amazinga amane okusheshisa: Okujwayelekile, Okusheshayo (umzamo owodwa ophansi + izikhumbuzi zethuluzi), Super Fast (umzamo ophansi kakhulu + amathuluzi anqunyelwe ukubhala / web_search / web_fetch), Ultra (ingxoxo yeqembu)
- Kusukela ku-v1.10 i-Ultra iphoqelela ingxoxo yeqembu: Ukuhola kunika izindima → amalungu aphendula ngokufana → imodeli yamanje iyahlanganisa; imibono yamalungu ihlala ekucabangeni okuhlanganayo
- Baseline umfutho kuvimbela ratcheting; isilayida manual drag kabusha ijubane Standard; amalungu ehlulekile esikhundleni futhi cooldown-tracked, nge fallback emfudlaneni olusemthethweni

## Qala Ngokushesha

Faka i-`dsh-think-speed` kusuka kuphaneli ye-plugin ye-DSH noma `dsh plugin --profile desktop add dsh-think-speed`.
Vula imenyu yemodeli enekhono lokucabanga ukuze ubone isilayida nomugqa wejubane; lungisa usayizi / ukunemba kwe-Ultra ngaphansi kwebha eseceleni Okuningi → Ingxoxo yeqembu.
Umzila wokucabanga wamahhala udinga iBun yendawo kuWindows (`~/.bun/bin/bun.exe`), ngaphandle kokuqala kabusha i-DSH.

## Izidingo

Ideskithophu ye-DeepSeek Harness kanye nemodeli esekela imizamo yokucabanga; iBun yendawo iyadingeka kumalungu wamahhala.

## Amanothi

- Ukukhethwa kwejubane akuthumeli i-OpenAI service_tier (i-adaptha ye-DSH ayinayo inkambu enjalo); I-Super Fast ivimbela amathuluzi, ngakho shintsha emuva ukuze ifayela lifunde noma imiyalo yegobolondo.
- Ihunyushwe kusuka ku-Microqian2th/dsh-codex-effort-slider (MIT).

## Amalayisense Nezikweletu

[MIT] ((LICENSE); phezulu eMicroqian2th/dsh-codex-effort-slider yi-MIT.

---

Ukuze uthole imininingwane eyengeziwe, izithombe zesikrini kanye nedokhumenti ephelele, bheka [INDLELA EYENZEKAYO Yokufunda IsiShayina Esenziwe Lula](../../../README.md)

