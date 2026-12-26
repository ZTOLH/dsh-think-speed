[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider to MIT.

---

Szczegóły, zrzuty ekranu i uwagi techniczne znajdziesz w [Pełna dokumentacja po chińsku](../../../README.md)

