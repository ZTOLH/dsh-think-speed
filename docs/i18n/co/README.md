[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - Cuntrolli di ragiunamentu è di velocità per DSH

Cuntrolli di prufundità è velocità di pensamentu in stile ChatGPT integrati direttamente in u selettore di mudelli DeepSeek Harness. Adattatu da Microqian2th/dsh-codex-effort-slider (MIT), mantenendu u so slider di ragiunamentu è u ponte DOM mentre aghjunghjenu livelli di velocità chì cambianu veramente e richieste più discussioni di gruppu Ultra.

## Carattiristichi

- Ragionamentu slider mirrors u menu ufficiale di ragiunamentu.efforts count è defaultEffort; senza iniezione quandu u mudellu ùn manca di ragiunamentu (fail-open)
- Quattru livelli di velocità reale: Standard, Veloce (un sforzu più bassu + ricordi di l'uttellu), Super Veloce (sforzu più bassu + arnesi limitati à scrive/web_search/web_fetch), Ultra (discussione di gruppu)
- Dapoi v1.10 Ultra impone a discussione di u gruppu: Lead assigns roles → i membri rispundenu in parallelu → u mudellu attuale sintetizza; I punti di vista di i membri restanu in ragiunamentu colapsibile
- U sforzu di basa impedisce u ratcheting; Drag slider manuale resetta a velocità à Standard; I membri falluti sò rimpiazzati è rinfriscati-tracciati, cù fallback à u flussu ufficiale

## Avviu rapidu

Installa `dsh-think-speed` da u pannellu di plugin DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Apertura un menù di mudellu capace di ragiunamentu per vede u slider è a fila di velocità; cunfigurà Ultra size / precisione sottu sidebar More → Group Discussion.
A corsia di inferenza libera necessita Bun locale in Windows (`~/.bun/bin/bun.exe`), senza riavvia DSH.

## Riquisiti

DeepSeek Harness desktop è un mudellu chì sustene i sforzi di ragiunamentu; Bun locale opzionale per a corsia di i membri gratuiti.

## Note

- A selezzione di velocità ùn manda micca OpenAI service_tier (l'adattatore DSH ùn hà micca tali campu); Super Fast restringe l'utensili, cusì torna per letture di file o cumandamenti di shell.
- Adattatu da Microqian2th/dsh-codex-effort-slider (MIT).

## Licenza e crediti

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider hè MIT.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

