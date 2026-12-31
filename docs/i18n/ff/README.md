[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT-style tammugo luggi e jaawal hakkilol je ɗon nder DeepSeek Harness model picker. Wattinama diga Microqian2th/dsh-codex-effort-slider (MIT), je ɗon mari jaawal man be DOM bridge ha ɓesdugo dabareji jaawal je ɗo waylita do'aaje be matotiral Ultra group.

## Feddeeji

- Raasoning slider ɗon holla raasoning official menu's.efforts count and defaultEffort; wala injection to model don mari raasoning (fail-open)
- Dabareji jaangirde nayi: Standard, Fast (ballal go'o lesdi + kujeji je ɗon siftina), Super Fast (balla ɓurɗum famɗugo + kujejeji je haani winda/web_search/web_fetch), Ultra (jum huwugo nder kawtal)
- Gila v1.10 Ultra ɗon waɗa matotiral nder kawtal: Arduɗo hokkata kujeji → ummatore jaaboto ha wakkere woore → misaalu jonta ɗon hawta; ra'ayi ummatore ɗon nder numol je foofata
- Baseline effort ɗon haɗida ratcheting; manual slider drag resets speed to Standard; membaaji je accaama ɓe waylata be cooldown-tracked, be fallback ha official stream

## Fedde fuɗɗam

Wurtin `dsh-think-speed` diga panel plugin DSH mala `dsh plugin --profile desktop add dsh-think-speed`.
Maɓɓite menu model je footi hujja ngam yi'ugo slider be rowji speed; setta Ultra size/precision ha les sidebar More → Group Discussion.
Laan je ɗon mari naffuda yiɗi Bun ha Windows (`~/.bun/bin/bun.exe`), bila fuɗɗugo DSH.

## Kootol

DeepSeek Harness desktop be model je ɗon wallina dabareji faamugo; local Bun je ɗum footi waɗugo ngam limtol.

## Nootaaji

- Suɓol jaawal sendataako OpenAI service_tier (adapter DSH wala ngesa bana non); Super Fast hokkata kujeji, ngam maajum waylita haa jaɓɓorɗe defte mala komandooji shell.
- Wurtini diga Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credits

[MIT](../../../LICENSE); ɓaawo Microqian2th/dsh-codex-effort-slider woni MIT.

---

Ngam ɓeydiindi, fotooji e dokimintaaji fuu, ndaaruki [Fulfulde README Chinese Simplified](../../../README.md)

