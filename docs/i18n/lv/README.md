[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH argumentācijas un ātruma vadīklas

ChatGPT stila domāšanas dziļuma un ātruma vadīklas, kas iegultas tieši DeepSeek Harness modeļu atlasītājā. Pielāgots no Microqian2th/dsh-codex-effort-slider (MIT), saglabājot tā argumentācijas slīdni un DOM tiltu, vienlaikus pievienojot ātruma līmeņus, kas patiešām maina pieprasījumus, kā arī Ultra grupas diskusiju.

## Īpaši

- Reasoning slīdnis atspoguļo oficiālās izvēlnes argumentāciju. centienu skaits un noklusējumaEffort; bez injekcijas, ja modelim trūkst argumentācijas (neatteices)
- Četri reāli ātruma līmeņi: standarta, ātrs (vienu piepūli mazāks + atgādinājumi par rīkiem), īpaši ātrs (mazākā piepūle + rīki, kas paredzēti rakstīšanai/web_search/web_fetch), īpaši (grupas diskusija)
- Tā kā v1.10 Ultra nodrošina grupu diskusiju: vadošais piešķir lomas → dalībnieki atbild paralēli → pašreizējais modelis sintezē; dalībnieku viedokļi paliek saliekamā argumentācijā
- Bāzes piepūle novērš sprūdratu; manuālā slīdņa vilkšana atiestata ātrumu uz Standarta; Neveiksmīgie dalībnieki tiek aizstāti un tiek izsekoti ar atkāpšanos uz oficiālo straumi

## Spiediet ātri

Instalējiet `dsh-think-speed` no DSH spraudņa paneļa vai `dsh plugin --profile desktop add dsh-think-speed`.
Atveriet spriešanas iespēju modeļa izvēlni, lai redzētu slīdni un ātruma rindu; konfigurējiet Ultra lielumu/precizitāti zem sānjoslas Vairāk → Grupas diskusija.
Bezmaksas secinājumu joslai ir nepieciešama vietējā Bun operētājsistēmā Windows (`~/.bun/bin/bun.exe`), nerestartējot DSH.

## Prasības

DeepSeek Harness darbvirsma un modelis, kas atbalsta argumentācijas centienus; vietējā Bun pēc izvēles bezmaksas dalībnieku joslā.

## Piezīmes

- Ātruma izvēle nenosūta OpenAI service_tier (DSH adapterim šāda lauka nav); Super Fast ierobežo rīkus, tāpēc pārslēdzieties atpakaļ, lai lasītu failus vai čaulas komandas.
- Pielāgots no Microqian2th/dsh-codex-effort-slider (MIT).

## Licences & Kredīti

[MIT](../../../LICENSE); augšpus Microqian2th/dsh-codex-effort-slider ir MIT.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

