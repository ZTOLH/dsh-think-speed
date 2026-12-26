[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · **Hausa** · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Sarrafa Reasoning da Sauri don DSH

Sarrafa zurfin tunani da sauri salon ChatGPT da aka shigar kai tsaye a cikin mai zaɓar samfura na DeepSeek Harness. An daidaita shi daga Microqian2th/dsh-codex-effort-slider (MIT), yana riƙe mai zamewa na reasoning da gadar DOM, kuma yana ƙara matakan sauri da ke canza buƙatun gaske tare da tattaunawar rukuni ta Ultra.

## Manyan Siffofi

- Mai zamewa na reasoning yana nuna adadin reasoning.efforts da defaultEffort na ratsin hukuma; babu shigarwa idan samfurin bashi da reasoning (fail-open)
- Matakan sauri guda huɗu na gaske: Standard, Fast (effort ɗaya ƙasa + tunatarwar kayan aiki), Super Fast (mafi ƙasƙanci effort + kayan aiki iyakance ga write/web_search/web_fetch), Ultra (tattaunawar rukuni)
- Tun daga v1.10 Ultra yana tilasta tattaunawar rukuni: Lead ya raba matsayi → mambobi suna amsawa tare → samfurin yanzu ya haɗa; ra'ayoyin mambobi suna cikin reasoning mai ninkawa
- Tushen effort yana hana hawan sannu a hankali; jan mai zamewa da hannu yana mayar da sauri zuwa Standard; an maye gurbin mambobi da suka gaza tare da bin lokacin sanyaya, da komawa ga ratsin hukuma

## Fara Da Sauri

Shigar da `dsh-think-speed` daga kwamitin ƙari na DSH ko gudanar da `dsh plugin --profile desktop add dsh-think-speed`.
Buɗe jerin samfurin da ke da reasoning don ganin mai zamewa da layin sauri; saita girman/daidaiton Ultra a gefen More → Group Discussion.
Layin amfani kyauta yana buƙatar Bun na gida a Windows (`~/.bun/bin/bun.exe`), ba tare da sake farawa DSH ba.

## Abubuwan Da Ake Bukata

DeepSeek Harness na kwamfuta da samfurin da ke goyan bayan reasoning efforts; Bun na gida na zaɓi don layin mambobi kyauta.

## Bayanan Kula

- Zaɓin sauri baya aika OpenAI service_tier (adaftar DSH ba ta da wannan filin); Super Fast yana takaita kayan aiki, don haka koma baya lokacin karanta fayil ko amfani da umarnin shell.
- An daidaita shi daga Microqian2th/dsh-codex-effort-slider (MIT).

## Lasisi da Godiya

[MIT](LICENSE); asalin Microqian2th/dsh-codex-effort-slider MIT ne.

---

Don cikakkun bayanai, hotunan allo da bayanan fasaha, duba [Cikakken Takardar Sinanci](README.md)

