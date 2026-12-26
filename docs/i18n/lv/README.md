[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT stilā domāšanas dziļuma un ātruma vadības ierīces, kas tika iekļautas tieši DeepSeek Harness modeļa izvēlne.

## Īpaši

- Reasoning slider atspoguļo oficiālās menu redzienu.Redzināšanas centieni ir skaitīti un nav izpildīti; neiegūstot, ja modelim trūkst redzi (neatvērtēts)
- Katri reāli ātruma līmeņi: Standards, Fast (viena darba ieceri mazāka + rīku atgādinājumi), Super Fast (mazākās darba ieceri + rīki ierobežoti rakstīšanai/web_search/web_fetch), Ultra (grupas diskusija)
- Tā kā v1.10 Ultra ievieš grupas diskusiju: Lead piešķir funkcijas → dalībnieki atbild līdzīgi → pašreizējais modeļa sintezē; locekļu viedokļi paliek pārvērstā rezonācijā
- Izstādes sākuma rādītājs novērš uzlabojumu; manuālā pārvietotāja sleja ātrums atceļ līdz standartam; zaudētie locekļi tiek aizstāti un noņemts, lai atjaunotu oficiālo plūsmu

## Spiediet ātri

Izstāde `dsh-think-speed` no DSH Plugin panela vai `dsh plugin --profile desktop add dsh-think-speed`.
Atvērt modeļa menī, kas spēj domāt, lai redzētu pārklājumu un ātruma rādiju; konfigurēt Ultra lielumu/precīziju pa virzienu More → Grupas diskusija.
Atbalsta secinājuma līnija prasa vietējo Bun Windows (`~/.bun/bin/bun.exe`), bez DSH atstarts.

## Prasības

DeepSeek Harness dators un modeļa, kas atbalsta domāšanas centienus; vietējais Bun izvēles veids bezmaksas locekļu līnija.

## Piezīmes

- Spiediena izvēle nešķieta OpenAI service_tier (DSH adapteram nav šāda laukuma); Super Fast ierobežo rīkus, tāpēc atpakaļ pārvērsties failu lasīšanai vai šēla komandieriem.
- Apvienota no Microqian2th/dsh-codex-effort-slider (MIT).

## Licences & Kredīti

[MIT](../../../LICENSE); Upstream Microqian2th/dsh-codex-effort-slider ir MIT.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

