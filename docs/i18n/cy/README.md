[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Gweithredu a Chymryd ar gyfer DSH

Mae'r gweithredu a chymryd ar gyfer ymddangos yn cael ei gynnal yn y model ar gyfer DeepSeek Harness. Gweithredu ar gyfer Microqian2th/dsh-codex-effort-slider (MIT), yn cynnig y slider ar gyfer ymddangos a'r gweithredu ar gyfer y DOM, yn ddefnyddio y ffordd ar gyfer ymddangos.

## Mae'r nodweddion

- Mae'r slider ar gyfer ymddangos yn cynnig y gweithredu ar gyfer ymddangos yn y gweithredu ar gyfer y mynegiad a'r defaultEffort; nad oes injection pan mae model yn ddefnyddio ymddangos (gweithredu ar gyfer y mynegiad).
- Cymryd y ffordd ar gyfer ymddangos: Standard, Fast (un gweithredu ar gyfer ymddangos + gweithredu ar gyfer y mynegiad), Super Fast (gweithredu ar gyfer ymddangos yn ddefnyddio y mynegiad + y mynegiad yn cael ei gynnal i ddod o hyd i y mynegiad), Ultra (cymryd ar gyfer y mynegiad).
- O dan y 1.10, mae Ultra yn cynnig y cymryd ar gyfer y mynegiad: Gwnewch y rhai yn gweithredu → mae'r rhai yn cael ei gynnal yn fwyf → mae'r model yn cynnig; mae'r gweithredu ar gyfer y mynegiad yn cael ei gynnal yn ymyl.
- Mae'r gweithredu ar gyfer ymddangos yn cynnig y gweithredu ar gyfer ymddangos; mae'r gweithredu ar gyfer y mynegiad yn cynnig y gweithredu ar gyfer y mynegiad; mae'r rhai sydd yn ddefnyddio y mynegiad yn cael ei gynnal yn ymyl, ac yn cynnig y gweithredu ar gyfer y mynegiad.

## Dechreuad cyflym

Gwnewch `dsh-think-speed` o'r panel ar gyfer y plugin DSH neu `dsh plugin --profile desktop add dsh-think-speed`.
Gwnewch ar gyfer model o fewn y gweithredu, i ddod o fewn y slider a'r rhywyr o ffordd; gweithredu ar gyfer ymddangos Ultra yn y gwestai "More" → "Group Discussion".
Mae'r llynges gweithredu yn ddefnyddio Bun ar gyfer Windows (`~/.bun/bin/bun.exe`), gan fod yn ddefnyddio DSH.

## Gofynion

DeepSeek Harness a model sydd wedi'u gweithredu; mae Bun yn ddefnyddiol ar gyfer llynges gweithredu ar gyfer ymddangos.

## Nodynnau

- Mae'r gweithredu o fewn y gweithredu yn ddefnyddio service_tier OpenAI (mae DSH yn gweithredu ar gyfer y gwestai hyn); mae Super Fast yn cynnig ar gyfer y gweithredu, fodd bynnag mae'n rhaid i ddod o fewn ar gyfer y gweithredu ar gyfer y gweithredu.
- Gwnewch o Microqian2th/dsh-codex-effort-slider (MIT).

## Cyfarwydded & Credyd

[MIT](../../../LICENSE); mae'r gwestai Microqian2th/dsh-codex-effort-slider yn MIT.

---

Am fwy o fanylion, lluniau sgrin a chyfrifydrwydd llawn, gweler y [Ystyr geiriau:](../../../README.md)

