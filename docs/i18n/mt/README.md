[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Kontrolli ta' Raġunar u Veloċità għal DSH

Kontrolli tal-fond tal-ħsieb u tal-veloċità tal-istil ChatGPT inkorporati direttament fil-picker tal-mudell DeepSeek Harness. Adattat minn Microqian2th/dsh-codex-effort-slider (MIT), iżomm is-slider tar-raġunament tiegħu u l-pont DOM filwaqt li jżid livelli ta 'veloċità li verament ibiddlu t-talbiet flimkien ma' diskussjoni tal-grupp Ultra.

## Karatteristiċi

- Is-slajder tar-raġunament jirrifletti r-raġunament tal-menu uffiċjali. għadd tal-isforzi u defaultEffort; ebda injezzjoni meta l-mudell ikun nieqes minn raġunament (fail-open)
- Erba' livelli ta' veloċità reali: Standard, Fast (sforz wieħed aktar baxx + tfakkiriet tal-għodda), Super Fast (l-inqas sforz + għodod ristretti għal write/web_search/web_fetch), Ultra (diskussjoni tal-grupp)
- Peress li v1.10 Ultra jinforza diskussjoni tal-grupp: Iċ-ċomb jassenja r-rwoli → il-membri jwieġbu b'mod parallel → il-mudell attwali jissintetizza; l-opinjonijiet tal-membri jibqgħu f'raġunament kollassabbli
- L-isforz tal-linja bażi jipprevjeni ratcheting; slider manwali drag reset veloċità għal Standard; membri falluti huma sostitwiti u cooldown-traċċati, ma fallback għall-fluss uffiċjali

## Bidu malajr

Installa `dsh-think-speed` mill-pannell tal-plugin DSH jew `dsh plugin --profile desktop add dsh-think-speed`.
Iftaħ menu tal-mudell li kapaċi jirraġuna biex tara s-slajder u r-ringiela tal-veloċità; kkonfigurat Ultra daqs/preċiżjoni taħt sidebar Aktar → Diskussjoni tal-Grupp.
Il-korsija ta 'inferenza b'xejn teħtieġ Bun lokali fuq Windows (`~/.bun/bin/bun.exe`), mingħajr ma terġa' tibda DSH.

## Rekwiżiti

Id-desktop DeepSeek Harness u mudell li jappoġġja l-isforzi tar-raġunament; Bun lokali mhux obbligatorju għal korsija tal-membri b'xejn.

## Noti

- L-għażla tal-veloċità ma tibgħatx l-OpenAI service_tier (l-adapter DSH m'għandux qasam bħal dan); Super Fast jirrestrinġi l-għodod, għalhekk aqleb lura għal qari tal-fajls jew kmandi tal-qoxra.
- Adattat minn Microqian2th/dsh-codex-effort-slider (MIT).

## Il-liċenzja u l-krediti

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider huwa MIT.

---

Għal aktar dettalji, skrinshots u dokumentazzjoni sħiħa, ara l- [QREDIJA KBISA Semplifikata taċ-Ċiniż](../../../README.md)

