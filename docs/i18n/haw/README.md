[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Hoʻohālike & Ka wikiwiki o nā kaohi no DSH

ChatGPT-style e noʻonoʻo ana i ka hohonu a me nā hoʻonohonoho wikiwiki i hoʻokomo ʻia ma ke koho o ka hōʻailona DeepSeek Harness. Hoʻololi mai Microqian2th / dsh-codex-effort-slider (MIT), mālama i kāna slider reasoning a DOM Bridge, a hoʻohui i nā pae wikiwiki e hoʻololi pono ai i nā noi a me ka Ultra group discussion.

## Nā Hiʻohiʻona

- Hoʻomālamalama ka slider Reasoning i ka helu o nā ho'āʻo reasoning.efforts a me defaultEffort; ʻaʻohe injectable inā he hewa ka hōʻike (fail-open)
- Ekolu mau pae wikiwiki maoli: Standard, Fast (ʻo ka hoʻoikaika ʻana i kahi mea liʻiliʻi + nā hōʻailona pono), Super Fast (ka hana haʻahaʻa loa + nā pono e kāohi ʻia ai ke kākau / web_search / web _fetch), Ultra (kūkā kamaʻilio pū)
- Mai ka v1.10 Ultra e hoʻokō i nā kamaʻilio pūʻulu: Hoʻonohonoho ʻia nā mea alakaʻi → Nā lālā e pane ana i kahi papa kuhikuhi like → nā hōʻailona o kēia manawa; nā manaʻo a me nā hoaaloha e noho nei i ka noʻonoʻo collapsible
- Hoʻokau ka hana o ke kumuwaiwai i ka ratcheting; hoʻihoʻi nā slider manual i ka wikiwiki i Standard; e hoʻololi ʻia a mālama ʻia nā mea kūkākūkā hewa, me ka hōʻemi ʻana i ka mana o ka pūnaewele

## Ka hoʻomaka wikiwiki

Hoʻokomo i ka `dsh-think-speed` mai ka papahele plugina DSH a i ʻole `dsh plugin --profile desktop add dsh-think-speed`.
Hoʻouka i kahi papa kuhikuhi hoʻohālikelike hiki ke noʻonoʻo e ʻike ai i ka slider a me ka wikiwiki; hoʻonohonoho i ka nui / pololei o Ultra ma lalo o ka sidebar More → Group Discussion.
Ka mea e pono ai ka hoʻokō ʻana i nā alanui manuahi ma Windows (`~/.bun/bin/bun.exe`), me ka DSH hou.

## Nā pono

DeepSeek Harness desktop a me kahi hoʻolālā e kākoʻo ana i nā hana hōʻike; Bun kūloko koho no ka mea hoʻohana manuahi.

## Nā Mana

- ʻAʻole e hoʻouna ka koho wikiwiki i ka OpenAI service_tier (ʻaʻohe wahi like o ke kāleka DSH); Hoʻokuʻu nui nā pono hana Super Fast, no laila e ho'āʻo hou ana no ka heluhelu faila a i ʻole nā ​​hōʻailona shell.
- Hoʻololi mai Microqian2th/dsh-codex-effort-slider (MIT).

## Kaʻana like & Credits

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider ka MIT.

---

No nā kiko'ī hou aʻe, screenshots a me ka palapala piha, e nānā i [Full Chinese hoʻohālike README](../../../README.md)

