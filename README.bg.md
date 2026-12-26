[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · **Български** · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Управление на размисъл и скорост за DSH

Управление на дълбочината на мислене и скоростта в стил ChatGPT, вградено директно в избора на модели на DeepSeek Harness. Адаптирано от Microqian2th/dsh-codex-effort-slider (MIT) със запазени плъзгач за размисъл и DOM мост, плюс нива на скорост, реално променящи заявките, и Ultra групова дискусия.

## Основни функции

- Плъзгачът за размисъл отразява броя reasoning.efforts и defaultEffort от официалното меню; без инжектиране, когато моделът не размисля (fail-open)
- Четири реални нива на скорост: Standard, Fast (едно ниво по-ниско + напомняния за инструменти), Super Fast (най-ниско ниво + инструменти, ограничени до write/web_search/web_fetch), Ultra (групова дискусия)
- От v1.10 Ultra налага групова дискусия: Lead разпределя роли → членовете отговарят паралелно → текущият модел обобщава; изгледите на членовете остават в сгъваемия размисъл
- Базово ниво предотвратява ескалация; ръчно влачене връща скоростта на Standard; неуспелите членове се заместват с отчитане на cooldown и резерв към официалния поток

## Бърз старт

Инсталирайте `dsh-think-speed` от панела с плъгини на DSH или с `dsh plugin --profile desktop add dsh-think-speed`.
Отворете менюто на модел с поддръжка на размисъл, за да видите плъзгача и реда със скоростта; настройте размер/точност на Ultra от страничния панел Още → Групова дискусия.
Безплатната линия за изводи изисква локален Bun на Windows (`~/.bun/bin/bun.exe`), без рестарт на DSH.

## Системни изисквания

DeepSeek Harness Desktop и модел с поддръжка на усилия на размисъл; локален Bun е опционален за безплатната линия на членовете.

## Бележки

- Изборът на скорост не изпраща OpenAI service_tier (адаптерът на DSH няма това поле); Super Fast ограничава инструментите, затова се върнете назад за четене на файлове или shell команди.
- Адаптирано от Microqian2th/dsh-codex-effort-slider (MIT).

## Лиценз и признание

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider е MIT.

---

За всички подробности, екранни снимки и технически бележки вижте [Пълна документация на китайски](README.md)

