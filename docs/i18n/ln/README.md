[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls mpo na DSH

Na lolenge ya ChatGPT, bozindo mpe vitesi ya kokanisa ekangami na DeepSeek Harness model picker. Ekangami na Microqian2th/dsh-codex-effort-slider (MIT), kobatelaka motango na yango mpe DOM bridge wana ezali kobakisa vitesi oyo ekoki kobongola bosengi na lisanga na masolo ya etuluku Ultra.

## Bizaleli

- Esika ya kofungola ekokani na oyo ya menu.efforts count and defaultEffort; no injection when the model lacks reasoning (fail-open)
- Ba niveaux minei ya vitesse: Standard, Fast (effort moko moke + ba rappels ya outil), Super Fast (efforts ya muke + ba outils oyo ezali kaka mpo na kokoma/web_search/web_fetch), Ultra (discussion en groupe)
- Uta v1.10 Ultra ekotisa bosololi na etuluku: Mokambi apesaka mikumba → basangani bayanolaka nzela moko → modèle ya sika esangisaka; makanisi ya basangani etikala na likanisi oyo ekoki kobaluka
- Motango ya ebandeli epekisaka kobaluka; motango ya kokita na yango ezongisaka vitesi na Standard; biteni oyo bizali kosala malamu te ekatamaka esika mosusu mpe elandaka nzela ya kokita, na kozonga nsima na molɔngɔ́ ya bosolo

## Kobanda mbangu

Kotia `dsh-think-speed` na panneau ya plugin ya DSH to `dsh plugin --profile desktop add dsh-think-speed`.
Fungola menu ya modele oyo ezali na makoki ya kokanisa mpo omona molongo ya kobaluka mpe ya vitesi; bongisá Ultra size/precision na nse ya barre latérale More → Group Discussion.
Nzela ya bososoli ya ofele esengi Bun na Windows (`~/.bun/bin/bun.exe`), kozanga kozongisa DSH.

## Masɛngami

DeepSeek Harness desktop mpe modele ya kosunga misala ya kokanisa; local Bun optional mpo na ba membres ya ofele.

## Ba notes

- Koponama ya lombangu etindaka te service_tier ya OpenAI (adapteur DSH ezali na esika wana te); Super Fast ekangi bisaleli, yango wana zongá nsima mpo na botangi ba fichier to mitindo ya shell.
- Euti na Microqian2th/dsh-codex-effort-slider (MIT).

## Licence & Credits

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider ya liboso ezali MIT.

---

Mpo na koyeba makambo mosusu, ba screenshots mpe mikanda nyonso, talá [LITEYA ya ordinatɛrɛ mobimba na monɔkɔ ya Chinois](../../../README.md)

