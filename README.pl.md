[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · **Polski** · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Sterowanie rozumowaniem i szybkością dla DSH

Kontrola głębokości myślenia i szybkości w stylu ChatGPT, osadzona bezpośrednio w selektorze modeli DeepSeek Harness. Zaadaptowana z Microqian2th/dsh-codex-effort-slider (MIT), zachowuje suwak rozumowania i most DOM, dodając poziomy szybkości realnie zmieniające zapytania oraz dyskusję grupową Ultra.

## Główne funkcje

- Suwak rozumowania odzwierciedla liczbę reasoning.efforts i defaultEffort z oficjalnego menu; brak wstrzykiwania, gdy model nie rozumuje (fail-open)
- Cztery rzeczywiste poziomy szybkości: Standard, Fast (poziom niżej + przypomnienia o narzędziach), Super Fast (najniższy poziom + narzędzia ograniczone do write/web_search/web_fetch), Ultra (dyskusja grupowa)
- Od v1.10 Ultra wymusza dyskusję grupową: Lead przydziela role → członkowie odpowiadają równolegle → bieżący model syntetyzuje; widoki członków pozostają w zwijanej sekcji rozumowania
- Bazowy poziom zapobiega eskalacji; ręczne przeciągnięcie resetuje szybkość do Standard; nieudani członkowie są zastępowani z ewidencją cooldownu i fallbackiem do oficjalnego strumienia

## Szybki start

Zainstaluj `dsh-think-speed` z panelu wtyczek DSH lub poleceniem `dsh plugin --profile desktop add dsh-think-speed`.
Otwórz menu modelu obsługującego rozumowanie, aby zobaczyć suwak i rząd szybkości; ustaw rozmiar/precyzję Ultra w panelu Więcej → Dyskusja grupowa.
Darmowa ścieżka inferencji wymaga lokalnego Bun w Windows (`~/.bun/bin/bun.exe`), bez restartowania DSH.

## Wymagania systemowe

DeepSeek Harness Desktop i model obsługujący poziomy rozumowania; lokalny Bun opcjonalny dla darmowej ścieżki członków.

## Uwagi

- Wybór szybkości nie wysyła OpenAI service_tier (adapter DSH nie ma tego pola); Super Fast ogranicza narzędzia, więc wróć do Standard przed odczytem plików lub poleceniami powłoki.
- Zaadaptowana z Microqian2th/dsh-codex-effort-slider (MIT).

## Licencja i autorstwo

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider to MIT.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](README.md)

