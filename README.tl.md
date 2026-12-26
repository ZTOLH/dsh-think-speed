[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · **Filipino** · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Reasoning at Speed Controls para sa DSH

ChatGPT-style na kontrol sa lalim ng pag-iisip at bilis, direktang naka-embed sa model picker ng DeepSeek Harness. Inangkop mula sa Microqian2th/dsh-codex-effort-slider (MIT), pinanatili ang reasoning slider at DOM bridge, idinagdag ang mga antas ng bilis na tunay na nagbabago ng requests at ang Ultra group discussion.

## Mga Pangunahing Tampok

- Ang reasoning slider ay sumasalamin sa bilang ng reasoning.efforts at defaultEffort ng opisyal na menu; walang injection kung walang reasoning ang modelo (fail-open)
- Apat na tunay na antas ng bilis: Standard, Fast (isang antas na mas mababa + tool reminders), Super Fast (pinakamababang antas + tool na limitado sa write/web_search/web_fetch), Ultra (group discussion)
- Mula v1.10 pinapairal ng Ultra ang group discussion: Lead ang nagbabahagi ng roles → sabay-sabay na sumasagot ang mga miyembro → pinagsasynthesis ng kasalukuyang modelo; nananatili sa collapsible reasoning ang mga view ng miyembro
- Pinipigilan ng baseline effort ang pag-iral ng ratcheting; ang manu-manong paghila ay nagrereset ng bilis sa Standard; pinapalitan ang nabigong miyembro may cooldown tracking at fallback sa opisyal na stream

## Mabilis na Pagsisimula

I-install ang `dsh-think-speed` mula sa DSH plugin panel o `dsh plugin --profile desktop add dsh-think-speed`.
Buksan ang menu ng model na may reasoning support para makita ang slider at speed row; i-configure ang Ultra size/precision sa sidebar More → Group Discussion.
Ang libreng inference lane ay nangangailangan ng lokal na Bun sa Windows (`~/.bun/bin/bun.exe`), nang hindi ini-restart ang DSH.

## Mga Kinakailangan sa System

DeepSeek Harness Desktop at model na sumusuporta sa reasoning efforts; opsyonal ang lokal na Bun para sa libreng member lane.

## Mga Tala

- Ang pagpili ng bilis ay hindi nagpapadala ng OpenAI service_tier (walang ganoong field ang DSH adapter); pinipigilan ng Super Fast ang mga tool, kaya bumalik para sa pagbabasa ng file o shell commands.
- Inangkop mula sa Microqian2th/dsh-codex-effort-slider (MIT).

## Lisensya at Kredito

[MIT](LICENSE); ang upstream Microqian2th/dsh-codex-effort-slider ay MIT.

---

Para sa buong detalye, screenshot at teknikal na tala, tingnan ang [Buong dokumentasyong Tsino](README.md)

