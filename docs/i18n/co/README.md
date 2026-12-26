[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Ragiunamentu e Controlli di Velocità pi DSH

Controlli di prufundità è velocitati in stile ChatGPT incorporati direttamente ntô selettori di mudellu DeepSeek Harness. Adattatu da Microqian2th/dsh-codex-effort-slider (MIT), mantenennu u so cursori di raggiunamentu e DOM bridge, agghiuncendu livelli di velocità ca cambianu veramente li dumande più discurriri di gruppu Ultra.

## Carattiristichi

- lu cursori di raggiunamentu rifletti u conteghju ufficiali dî menu reasoning.efforts e defaultEffort; nudda iniezzioni quannu ô mudellu manca lu raggiunimentu (fail-open)
- Quattru livelli di velocitati vera: Standard, Fast (un sforzu menu + riminder strumentu), Super Fast (sforzu più bassu + strumenti limitati à scrittura/web_search/web _fetch), Ultra (discussione di gruppu)
- Da v1.10 Ultra forza discussioni di gruppu: Lead assigna ruoli → membri risponde in parallelu → mudellu attuale sintetizza; vista membru rimane in raggiunamentu collassabile
- U sforzu di basa impedisci u ratcheting; u cursori manuali ripristina a velocità à Standard; i membri falliti sò sustituiti e seguitati da un cooldown, cù una ricuperazione versu u flussu ufficiale

## Avviu rapidu

Installa `dsh-think-speed` di u pannellu DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Aprite un menù di mudellu capaci di raggiunamentu per vede u cursore è a fila di velocità; cunfigurate Ultra dimensione/precisione sottu à barra laterali Più → Discusssioni di gruppu.
U filu di infirizzioni libbira hà bisognu di un Bun locale supra Windows (`~/.bun/bin/bun.exe`), senza riavviari DSH.

## Riquisiti

DeepSeek Harness desktop e un mudellu di supportu a li sforzi di raggiunamentu; Bun locale opziunale per la corsia libera.

## Note

- La scelta di la velocitati nun manda OpenAI service_tier (l'adattaturi DSH nun havi stu campu); Super Fast ristrizzioni strumenti, quinni passa a lettura di file o comandi shell.
- Adattatu di Microqian2th/dsh-codex-effort-slider (MIT).

## Licenza e crediti

[MIT](../../../LICENSE); u cursori di sforzu Microqian2th/dsh-codex è MIT.

---

Pi cchiù dettagghi, screenshots e documentazzioni cumpleta, vidi u situ web di [README Cinisi Simplificatu Completu](../../../README.md)

