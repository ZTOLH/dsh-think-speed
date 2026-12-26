[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Érvelés- és sebességszabályozás DSH-hoz

ChatGPT-stílusú gondolkodási mélység- és sebességszabályozás, közvetlenül a DeepSeek Harness modellválasztójába ágyazva. A Microqian2th/dsh-codex-effort-slider (MIT) alapján készült, megőrizve az érvelési csúszkát és a DOM-hidat, hozzáadva a kéréseket ténylegesen módosító sebességi szinteket és az Ultra csoportvitát.

## Fő funkciók

- Az érvelési csúszka tükrözi a hivatalos menü reasoning.efforts számát és defaultEffort értékét; nem injektál, ha a modell nem érvel (fail-open)
- Négy valódi sebességi szint: Standard, Fast (egy szinttel alacsonyabb + eszköz-emlékeztetők), Super Fast (legalacsonyabb szint + eszközök korlátozva write/web_search/web_fetch), Ultra (csoporta beszélgetés)
- Az v1.10 óta az Ultra kötelező csoportvitát ír elő: Lead szerepeket oszt ki → tagok párhuzamosan válaszolnak → a jelenlegi modell összegzi; a tagnézetek az összecsukható érvelésben maradnak
- Az alapszint megakadályozza az eszkalációt; kézi húzás Standardra állítja a sebességet; a sikertelen tagokat rendszeresen cseréli cooldown-nyilvántartással, a hivatalos adatfolyamra esve vissza

## Gyors indítás

Telepítse a `dsh-think-speed` bővítményt a DSH bővítménypanelről vagy a `dsh plugin --profile desktop add dsh-think-speed` paranccsal.
Nyisson meg egy érvelést támogató modellmenüt a csúszka és a sebességsor megtekintéséhez; az Ultra méretét/pontosságát az oldalsáv További → Csoportvita menüben állíthatja.
Az ingyenes következtetési sáv Windowson helyi Bun-t igényel (`~/.bun/bin/bun.exe`), a DSH újraindítása nélkül.

## Rendszerkövetelmények

DeepSeek Harness Desktop és érvelési erőfeszítést támogató modell; helyi Bun opcionális az ingyenes tagsávhoz.

## Megjegyzések

- A sebességválasztás nem küld OpenAI service_tier mezőt (a DSH adapternek nincs ilyen mezője); a Super Fast korlátozza az eszközöket, ezért fájlolvasáshoz vagy parancssori műveletekhez váltson vissza.
- A Microqian2th/dsh-codex-effort-slider (MIT) alapján készült.

## Licenc és köszönetnyilvánítás

[MIT](../../../LICENSE); a upstream Microqian2th/dsh-codex-effort-slider MIT.

---

A részletekért, képernyőképekért és műszaki megjegyzésekért lásd [Teljes kínai dokumentáció](../../../README.md)

