[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · **Română** · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Controlul raționamentului și vitezei pentru DSH

Controlul profunzimii gândirii și al vitezei în stil ChatGPT, încorporat direct în selectorul de modele DeepSeek Harness. Adaptat din Microqian2th/dsh-codex-effort-slider (MIT), păstrând glisorul de raționament și puntea DOM, cu niveluri de viteză care modifică efectiv cererile și discuție de grup Ultra.

## Funcții principale

- Glisorul de raționament reflectă numărul reasoning.efforts și defaultEffort din meniul oficial; fără injecție când modelul nu raționează (fail-open)
- Patru niveluri reale de viteză: Standard, Fast (un nivel mai jos + reminder-uri de instrumente), Super Fast (cel mai mic nivel + instrumente limitate la write/web_search/web_fetch), Ultra (discuție de grup)
- Începând cu v1.10 Ultra impune discuția de grup: Lead atribuie roluri → membrii răspund în paralel → modelul curent sintetizează; vizualizările membrilor rămân în raționamentul pliabil
- Nivelul de bază previne escaladarea; tragerea manuală resetează viteza la Standard; membrii eșuați sunt înlocuiți cu urmărire cooldown și rezervă la fluxul oficial

## Pornire rapidă

Instalează `dsh-think-speed` din panoul de pluginuri DSH sau `dsh plugin --profile desktop add dsh-think-speed`.
Deschide meniul unui model cu suport de raționament pentru a vedea glisorul și rândul de viteză; configurează dimensiunea/precizia Ultra în bara laterală Mai mult → Discuție de grup.
Calea de inferență gratuită necesită Bun local pe Windows (`~/.bun/bin/bun.exe`), fără repornirea DSH.

## Cerințe de sistem

DeepSeek Harness Desktop și un model care suportă eforturi de raționament; Bun local opțional pentru calea gratuită a membrilor.

## Note

- Selecția vitezei nu trimite OpenAI service_tier (adaptatorul DSH nu are acest câmp); Super Fast restricționează instrumentele, deci revino înapoi pentru citirea fișierelor sau comenzi shell.
- Adaptat din Microqian2th/dsh-codex-effort-slider (MIT).

## Licență și credite

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider este MIT.

---

Pentru detalii complete, capturi de ecran și note tehnice, consultați [Documentație completă în chineză](README.md)

