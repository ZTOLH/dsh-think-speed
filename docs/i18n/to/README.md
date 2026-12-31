[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Fakafuofua & Speed Controls ki he DSH

ChatGPT-style thinking depth and speed controls embedded directly in the DeepSeek Harness model picker. Adapted from Microqian2th/dsh-codex-effort-slider (MIT), ke tau'i ai hono fakangatangata slider mo e DOM bridge pea ma'u ha ngaahi tu'unga vave 'oku nau lava ke vahevahe lelei ange e fehu'i, plus Ultra group discussion.

## Faka'aonga'i

- Ko e slider Reasoning ko ha faka'ata ki he me'angaue 'o e menu hono hiva, reasoning.efforts count mo defaultEffort; ʻikai te ne fokotuʻu peá ke fai ha ngaahi fakakaukau (fail-open)
- E fā ngaahi tu'unga 'o e vave: Standard, Fa'u (ha taha ngaue lahi ange + fakahinohino me'angaue), Super Fa'ua (fakahinohino makehe ki he script/web_search/web _fetch), Ultra (fotunga)
- Ko e v1.10 Ultra faka'aonga'i 'a e talanoa mo e kau kulupu: Lead tukuha'u ngaahi tu'unga → he hoa ngaue ke tali ki ai → ko e founga kuo hiki; Member views nofo i he reasoning collapsible
- ʻOku fakaʻaongaʻi e ngaahi meʻa ke malu ai; ko e slider manual kuo tānaki ki he vave ki he STANDARD; ko hono fakaʻaiʻai 'o e kau tangata naʻe faifaipeá mo e cooldown-tracked, pea mo ha toe fokotuʻu atu ki he ongoongo ngāue

## Fakahingoa ʻo e Faʻahinga

Faka'aonga'i `dsh-think-speed` mei he paneli plugin DSH pe `dsh plugin --profile desktop add dsh-think-speed`.
Fakafuofua ha me'angaue fakangatangata-fakahoha'asi 'o e ngaahi founga ke vakai ki he slider mo e taha; configurate Ultra size / precision under sidebar More → Group Discussion.
Ko e faka'ata 'a e ngaahi fiema'u 'o e nofoanga fakangatangata 'i he Windows (`~/.bun/bin/bun.exe`), ʻoku 'ikai ke toe fokotu'u DSH.

## Requirements

DeepSeek Harness desktop mo ha ngaahi founga tokoni ki he ngaahi ngaue faka'aonga'i; Bun fonua 'oku fie ma'u ke tau'ataina e taha.

## Fakahinohino

- ʻOku ʻikai tuku e ngaahi founga 'o e kau ngaue ki he OpenAI service_tier (ʻoku ʻikai ha fa'ahinga tu'unga ko ia 'i he adapter DSH); Ko e Super Fast kuo fakangatangata ai e ngaahi me'angaue, pea mo e liliu ange ke ako ai e faila pe e fekau shell.
- Faka'aonga'i mei Microqian2th/dsh-codex-effort-slider (MIT).

## Laiseni mo e ngaahi totongi

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ko e MIT.

---

ʻI he ngaahi fakamatala lahi ange, screenshots mo e ngaahi tohi ngāue kotoa pē, vakai ki [Full Simplified Chinese README](../../../README.md)

