[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed - Redenen en snelheidskontrôles foar DSH

ChatGPT-styl tinken djipte en snelheid kontrôles direkt ynbêde yn de DeepSeek Harness model picker. Oanpast fan Microqian2th/dsh-codex-effort-slider (MIT), hâldt syn redenaasje-slider en DOM-brêge, wylst snelheidsnivo's tafoege wurde dy't fersiken wirklik feroarje plus Ultra-groepdiskusje.

## Funksjes

- Redenearje slider spegelet de offisjele menu's redenearring. ynspanningen telle en standertEffort; gjin ynjeksje as it model redenearring mist (mislearre iepen)
- Fjouwer echte snelheidsnivo's: Standert, Fluch (ien poging leger + arkherinneringen), Super Fast (leechste ynspanning + ark beheind ta skriuwen/web_search/web_fetch), Ultra (groepdiskusje)
- Sûnt v1.10 Ultra hanthavenet groep diskusje: Lead jout rollen → leden antwurd yn parallel → aktuele model synthesizes; lid views bliuwe yn ynklapbere redenearring
- Baseline ynspannings foarkomt ratcheting; hânmjittich slider slepen set de snelheid werom nei Standert; mislearre leden wurde ferfongen en cooldown-tracked, mei fallback nei de offisjele stream

## Snelstart

Ynstallearje `dsh-think-speed` fanút it DSH-pluginpaniel of `dsh plugin --profile desktop add dsh-think-speed`.
Iepenje in redenearring-kapabel modelmenu om de slider en snelheidsrige te sjen; konfigurearje Ultra grutte / presyzje ûnder sydbalke Mear → Groepdiskusje.
De frije konklúzjebaan hat lokale Bun nedich op Windows (`~/.bun/bin/bun.exe`), sûnder DSH opnij te starten.

## Fersiken

DeepSeek Harness buroblêd en in model stypjende redenearring ynspannings; lokale Bun opsjoneel foar frije lid lane.

## Notysje

- Speed ​​seleksje stjoert gjin OpenAI service_tier (de DSH-adapter hat gjin sa'n fjild); Super Fast beheint ark, dus wikselje werom foar bestânlêzen of shell-kommando's.
- Oanpast fan Microqian2th / dsh-codex-effort-slider (MIT).

## Lisinsje en tankbewiis

[MIT](../../../LICENSE); streamop Microqian2th/dsh-codex-effort-slider is MIT.

---

Foar mear details, skermfoljekopyen en folsleine dokumintaasje sjoch de [Folslein ienfâldich Sjineesk READMEName](../../../README.md)

