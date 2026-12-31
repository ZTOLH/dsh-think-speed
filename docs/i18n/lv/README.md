[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Izpratnes un ātruma kontroli DSH

ChatGPT stilā izpratnes dziļums un ātrums, iekļauts tieši DeepSeek Harness modelu izvēlē. Izmantojies no Microqian2th/dsh-codex-effort-slider (MIT), saglabājot izpratnes slīdēju un DOM bridžu, pievienojot ātruma līmeņus, kas tieši maina pieprasījumus, un Ultra grupas diskusiju.

## Īpaši

- Izpratnes slīdējs atspiež oficiālās izvēles izpratnes.efforts skaitu un defaultEffort; nepieciešamības izpratnes atļauj (izslēgšana)
- Četri reāli ātruma līmeņi: Standard, ātrs (viens mazāks izpratnes līmenis + rādījumi par palīdzību), Ātrs (mazākais izpratnes līmenis + palīdzība ierobežota uz rakstīšanu un mācību meklēšanu), Ultra (grupas diskusija)
- No v1.10 Ultra izpildīt grupas diskusiju: Vienotais piešķir rolēs → dalībnieki atbild paralēli → pašreizējais modelis sintezē; dalībnieku skatījumi paliek kollapsētā izpratnes blokā
- Bāzes izpratnes līmenis iepriekšējiem izpratnes mainīgiem; rokās slīdēja pārmetums atgriež ātrumu uz Standard; nepieciešamības dalībnieki tiek aizvietoti un izmanto koledu, ar atgriešanu uz oficiālo strāvu

## Spiediet ātri

Instalēt `dsh-think-speed` no DSH plugins panela vai `dsh plugin --profile desktop add dsh-think-speed`.
Atvērt modelu īpašību, kas atbalsta izpratni, lai redzētu slīdējumu un ātruma rindu; konfigurēt Ultra izmēru/unārību pārējās sadaļās "Vairāk" → "Grupas diskusija".
Bez maksas izpratnes ceļš nepieciešamība, lai būtu vietējais Bun Windows (`~/.bun/bin/bun.exe`), bez DSH atjauninājuma.

## Prasības

DeepSeek Harness desktop un modelis, kas atbalsta izpratni, izpratnes darbības; vietējais Bun ir nepieciešams tikai bez maksas locekļa ceļā.

## Piezīmes

- Ātruma izvēles apgriež OpenAI service_tier (DSH adapterā nav tāda lauka); "Mazāk ātrs" ierobežo instrumentus, tāpēc atgriežas uz to, lai varētu lasīt failus vai izdarīt shell komandu.
- Izmantojot Microqian2th/dsh-codex-effort-slider (MIT).

## Licences & Kredīti

[MIT](../../../LICENSE); augšupējais Microqian2th/dsh-codex-effort-slider ir MIT.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

