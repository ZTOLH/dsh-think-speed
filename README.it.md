[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · **Italiano** · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — profondità e velocità di ragionamento per DSH

Controlli «profondità + velocità» in stile ChatGPT direttamente nel selettore dei modelli di DeepSeek Harness. Adattato da Microqian2th/dsh-codex-effort-slider (MIT): mantiene cursore e ponte DOM e aggiunge livelli di velocità che modificano davvero la richiesta più la discussione di gruppo Ultra.

## Funzionalità principali

- Il cursore replica esattamente reasoning.efforts e defaultEffort del menu ufficiale; non viene iniettato se il modello non ragiona (fail-open)
- Quattro livelli effettivi: Standard, Veloce (un livello sotto + promemoria strumenti), Super veloce (minimo + solo write/web_search/web_fetch), Ultra (discussione di gruppo)
- Dalla v1.10 Ultra impone la discussione: Lead assegna i ruoli → membri in parallelo → il modello corrente sintetizza; le opinioni restano nel blocco di ragionamento comprimibile
- Livello base evita discese cumulative; trascinare a mano riporta a Standard; sostituzione e cooldown dei membri falliti e fallback al flusso ufficiale

## Avvio rapido

Installa `dsh-think-speed` dal pannello plugin di DSH oppure `dsh plugin --profile desktop add dsh-think-speed`.
Apri il menu di un modello con ragionamento per vedere cursore e riga velocità; configura Ultra in barra laterale → Altro → Discussione di gruppo.
La corsia gratuita richiede Bun locale su Windows (`~/.bun/bin/bun.exe`), senza riavviare DSH.

## Requisiti

DeepSeek Harness Desktop con un modello che supporti livelli di ragionamento; Bun locale opzionale per la corsia gratuita.

## Note

- La velocità non invia OpenAI service_tier (campo assente nell'adattatore DSH); Super veloce limita gli strumenti — torna a Standard/Veloce per leggere file o eseguire comandi.
- Adattato da Microqian2th/dsh-codex-effort-slider (MIT).

## Licenza e crediti

[MIT](LICENSE); l'upstream Microqian2th/dsh-codex-effort-slider è MIT.

---

Per dettagli completi, screenshot e note tecniche, consultare [Documentazione completa in cinese](README.md)
