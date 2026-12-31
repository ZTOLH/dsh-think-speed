[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls għal DSH

Il-kontroll tal-fond u l-veloċità tal-ħsieb fl-istil ChatGPT inkorporati direttament fil-picker tal-mudell DeepSeek Harness. Adattat minn Microqian2th/dsh-codex-effort-slider (MIT), li jżomm is-slaider tar-raġunament tiegħu u DOM bridge filwaqt li jżid il-livelli ta 'veloċità li verament ibiddlu t-talbiet flimkien mad-diskussjoni tal-grupp Ultra.

## Karatteristiċi

- Is-slider tar-raġunament jirrifletti r-raġunamenti tal-menu uffiċjali. l-isforzi jgħoddu u defaultEffort; l-ebda injezzjoni meta l-mudell ma jkollux raġunament (fail-open)
- Erba' livelli ta' veloċità reali: Standard, Fast (isforz wieħed inqas + tfakkiriet tal-għodda), Super Fast (l-inqas sforz + għodod ristretti biex jiktbu/web_search/web_fetch), Ultra (diskussjoni fil-grupp)
- Sa mill-v1.10 Ultra jinforza d-diskussjoni tal-grupp: Il-Premju jassenja r-rwoli → il-membri jirrispondu b'mod parallel → il-mudell attwali jissintetixxi; il-fehmiet tal-membri jibqgħu fir-raġunament kollabbli
- L-isforz tal-linja ta' bażi jipprevjeni r-ratcheting; ir-reżistenza manwali tas-slider tissettja mill-ġdid il-veloċità għal Standard; membri li naqsu jiġu sostitwiti u kkullati, b'fallback għall-fluss uffiċjali

## Bidu malajr

Installa `dsh-think-speed` mill-pannell tal-plugin DSH jew `dsh plugin --profile desktop add dsh-think-speed`.
Iftaħ menu tal-mudell li jista 'jirraġuna biex tara s-slider u r-ringiela ta' veloċità; ikkonfigura d-daqs/preċiżjoni Ultra taħt il-bar tal-ġenb Aktar → Diskussjoni fil-Grupp.
Il-linja ta' inferenza ħielsa teħtieġ Bun lokali fuq Windows (`~/.bun/bin/bun.exe`), mingħajr ma terġa' tibda DSH.

## Rekwiżiti

Id-desktop DeepSeek Harness u mudell li jappoġġja l-isforzi tar-raġunament; Bun lokali fakultattiv għal linja tal-membri b'xejn.

## Noti

- L-għażla tal-veloċità ma tibgħatx OpenAI service_tier (l-adattatur DSH m'għandux kamp bħal dan); Super Fast jirrestrinġi għodod, għalhekk ibiddlu lura għal qari ta 'fajl jew kmandi tal-qoxra.
- Adattat minn Microqian2th/dsh-codex-effort-slider (MIT).

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider huwa MIT.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

