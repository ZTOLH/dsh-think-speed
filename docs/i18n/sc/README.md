[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Controles de resonu e lestresa pro DSH

Controllu de sa lestresa e de sa profundidade de su pensamentu in istile ChatGPT incrustadu diretamente in su seletzionadore de modellos DeepSeek Harness. Adaptu dae Microqian2th/dsh-codex-effort-slider (MIT), mantenende su slider suo de resonu e ponte DOM agiunghende livellos de lestresa chi cambiant a beru sas rechertas prus sa discussione de grupu Ultra.

## Caraterìsticas

- Su cursore de resonu riflet su resonu de su menù ufitziale. sos isfortzos contant e pro impostazione predefinida Effort; no b'at iniezione cando su modellu non tenet resone (fail-open)
- Bator livellos de lestresa reales: Standard, Fast (unu isfortzu prus bassu + ammentadores de istrumentu), Super Fast (isfortzu prus bàsciu + istrumentos limitados a iscrìere/web_search/web_fetch), Ultra (discussione in grupu)
- Dae sa versione 1.10 Ultra imponet sa discussione de grupu: su leader assignat ruolos → sos membros rispondent in parallelu → su modellu atuale sintetizat; sas opiniones de sos membros abarrant in unu resonu collapsibile
- S'isfortzu de base impedit s'arriscu; sa velotzidade de su slider manuale torrat a istabilire sa lestresa a Standard; sos membros fallidos sunt sostituidos e sighidos cun su calldown, cun unu fallback a su flussu ufitziale

## Comintzu de s'isperimentu

Installare `dsh-think-speed` dae su pannellu de sos plugins DSH o `dsh plugin --profile desktop add dsh-think-speed`.
Aberit unu menù de modellu cun sa capatzidade de resonu pro bìdere su slider e sa fila de lestresa; configurat Ultra size/precision in sa barra laterale More → Group Discussion.
Sa lìnia de inferèntzia lìbera bisòngiat Bun locale in Windows (`~/.bun/bin/bun.exe`), sena torrare a cumintzare DSH.

## Requisitos

DeepSeek Harness desktop e unu modellu chi suportat sos isfortzos de resonu; local Bun opzionale pro sa carriera de sos membros lìberos.

## Notas

- Sa seletzione de lestresa no imbiat OpenAI service_tier (s'adattadore DSH non tenet unu campu gasi); Super Fast limitat sas istrumentas, tando torra a comintzare pro sas letziones de archìvios o cumandos de shell.
- Adaptu dae Microqian2th/dsh-codex-effort-slider (MIT).

## Licèntzia e creditos

[MIT](../../../LICENSE); a monte Microqian2th/dsh-codex-effort-slider est su MIT.

---

Pro prus detàllios, iscranes e documentatzione cumpleta, agatare su [Completa Lìtera de su chinesu simplificadu](../../../README.md)

