[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · **Nigerian Pidgin** · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Reasoning & Speed Controls for DSH

ChatGPT-style thinking depth and speed controls wey dey sit directly inside DeepSeek Harness model picker. Dem adapt am from Microqian2th/dsh-codex-effort-slider (MIT), keep di reasoning slider and DOM bridge, and add speed levels wey really change requests plus Ultra group discussion.

## Di Main Thing Dem

- Reasoning slider dey mirror official menu reasoning.efforts count and defaultEffort; no injection when model no get reasoning (fail-open)
- Four real speed levels: Standard, Fast (one effort lower + tool reminders), Super Fast (lowest effort + tools restricted to write/web_search/web_fetch), Ultra (group discussion)
- From v1.10 Ultra dey enforce group discussion: Lead assign roles → members answer parallel → current model synthesize; member views dey stay for collapsible reasoning
- Baseline effort dey prevent ratcheting; manual slider drag dey reset speed to Standard; failed members dey get substituted with cooldown tracking, plus fallback to official stream

## How to Start Am Quick

Install `dsh-think-speed` from DSH plugin panel or run `dsh plugin --profile desktop add dsh-think-speed`.
Open reasoning-capable model menu to see slider and speed row; set Ultra size/precision under sidebar More → Group Discussion.
Free inference lane need local Bun for Windows (`~/.bun/bin/bun.exe`), no need restart DSH.

## Wetin You Need

DeepSeek Harness desktop and model wey support reasoning efforts; local Bun optional for free member lane.

## Take Note

- Speed selection no send OpenAI service_tier (DSH adapter no get such field); Super Fast dey restrict tools, so switch back for file reads or shell commands.
- Adapted from Microqian2th/dsh-codex-effort-slider (MIT).

## License & Credit

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider na MIT.

---

For all di details, screenshots and technical notes, check [Full Chinese Doc](README.md)

