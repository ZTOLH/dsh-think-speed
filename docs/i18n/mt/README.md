[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls għal DSH

ChatGPT-style ħsieb fil-fond u l-veloċità kkontrollati inkorporati direttament fil DeepSeek Harness picker mudellu. Adattat minn Microqian2th / dsh-codex-effort-slider (MIT), iżżomm ir-raġunament slider u DOM pont filwaqt li jżid livelli tal-veloċità li verament jinbidlu talbiet flimkien Ultra diskussjoni tal-grupp.

## Karatteristiċi

- L-islider tar-raġunament jirrifletti r-raġuniment tal-menu uffiċjali. l-isforzi jgħaddu u depożitu; ebda injezzjoni meta l-mudell ma jkollux raġunament (fal-open)
- Erba' livelli reali ta' veloċità: Standard, Fast (is-saħħa waħda inqas + tifkira tal-għodda), Super Fast (is -saħħa aktar baxxa + għodod ristretti għall-kitba/web_search/web_fetch), Ultra (diskussjoni fil-grupp)
- Minn v1.10 Ultra timplimenta diskussjoni tal-grupp: Lead assenja rwol → membri jwieġbu parallel → mudellu kurrenti sintetiċi; ħarsa membru jibqgħu fil-raġunament kolabbli
- L-isforz tal-linja bażi jipprevjeni l-għamla; is-slider tar-rabju manwali jirreseta veloċità għal Standard; il-membri falliti jiġu sostitwiti u jittraċċjaw it-tkessiħ, b'waqfien lura għall-fluss uffiċjali

## Bidu malajr

Installa `dsh-think-speed` mill-panew tal-plugin DSH jew `dsh plugin --profile desktop add dsh-think-speed`.
Ftaħ menu ta ' mudell li jista ' jirraġuna biex tara l- slider u r- riga tal- veloċità; ikkontaminaw id-daqs Ultra / preċiżjoni taħt il- barra laterali Aktar → Diskussjoni fil- Grupp.
Il-linja ta' inferenza ħielsa teħtieġ Bun lokali fuq Windows (`~/.bun/bin/bun.exe`), mingħajr ma tibda mill-ġdid DSH.

## Rekwiżiti

DeepSeek Harness desktop u mudell li jappoġġja l-isforzi ta' raġunament; Bun lokali fakultattiv għal linja tal-membri ħielsa.

## Noti

- Is-soluzzjoni tal-veloċità ma tibgħatx OpenAI service_tier (l-addattur DSH m'għandux tali qasam); Super Fast jirrestrinġi l-għodod, għalhekk imorru lura għal qari ta 'fajls jew kummenti ta' shell.
- Adattat minn Microqian2th/dsh-codex-effort-slider (MIT).

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-isfort-slider huwa MIT.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

