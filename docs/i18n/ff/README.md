[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-style tammugo nder luggeeki be jaawal hakkilol je ɗon nder DeepSeek Harness model picker.

## Feddeeji

- Daliilaji darnugo ɗo holla daliilaji kuje man.
- Ladde nay je ɗon jaɓa: Standard, Fast (ballal go'o lesdi + e siftorɗe kujeji), Super Fast (balla ɓurɗum famɗugo + kujeji je haɓɓitaama ngam bindol/web_search/web_fetch), Ultra (haɓɓirgo nder kawtal)
- Gila v1.10 Ultra ɗon waɗa matotiral nder kawtal: Arduɗo hokkata kujeji → yimɓe jaaboto ha wakkere woore → misaalu jonta ɗon hawta; ra'ayi yimɓe ɗon jooɗi nder numol je footi ɓesda
- Baseline effort ɗon haɗida ratcheting; manual slider drag resets speed to Standard; membaaji je wala kuugal ɗon waylita be cooldown-tracked, be fallback ha official stream

## Fedde fuɗɗam

Wurtin `dsh-think-speed` diga panel plugin DSH mala `dsh plugin --profile desktop add dsh-think-speed`.
Maɓɓu doolololji je ɗon mari sembe ngam yi'ugo darnde e laral; setta Ultra size/precision ha les sidebar More → Group Discussion.
Laan je ɗon mari haaje je ɗon mari haɓɓorde be Bun ha Windows (`~/.bun/bin/bun.exe`), bila fuɗɗam DSH.

## Kootol

DeepSeek Harness desktop be model je ɗon wallina dabareji; Bun je galle je ɗum footi waɗugo ngam limtol.

## Nootaaji

- Suɓol jaawal sendataa OpenAI service_tier (adapter DSH wala ngesa bana non); Super Fast ɗon suklana kujeji, ngam maajum wayla haa les ngam jangugo file ko boo komandooji shell.
- Wattinol diga Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credits

[MIT](../../../LICENSE); ɓaawo Microqian2th/dsh-codex-effort-slider woni MIT.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

