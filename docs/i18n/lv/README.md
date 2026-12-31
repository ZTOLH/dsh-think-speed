[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls for DSH

ChatGPT stila domāšanas dziļuma un ātruma kontroles, kas iekļautas tieši DeepSeek Harness modeļa izvēlnē. Pieņemts no Microqian2th/dsh-codex-effort-slider (MIT), saglabājot tā pamatotnes slīpmašīnu un DOM tiltu, pievienojot ātruma līmeņus, kas patiešām maina pieprasījumus plus Ultra grupas diskusiju.

## Īpaši

- Reasoning slider atspoguļo oficiālā menija argumentāciju.efforts count un defaultEffort; nav injekcijas, ja modelim trūkst argumentācijas (neatvērtas)
- Četri reālā ātruma līmeņi: Standarts, Ātrs (ar vienu spēju mazāks + rīku atgādinājumi), Super Ātrs ("mazākais spēks + rīki ierobežoti uz rakstīšanu/web_search/web_fetch"), Ultra (grupas diskusija)
- Kopš v1.10 Ultra nosaka grupas diskusiju: vadība piešķir funkcijas → dalībnieki atbild paralēli → pašreizējais modelis sintēzē; locekļu viedokļi paliek sadalāmajos apsvērumos
- Pamatlīnijas piepūle novērš triecienu; manuālais slīpmašīnas vilciens noved ātrumu uz standarta līmeni; bojātie elementi tiek aizstāti un izsekoti ar atdzesēšanas laiku, atgriežoties oficiālajā plūsmā

## Spiediet ātri

Instalē `dsh-think-speed` no DSH plugina paneļa vai `dsh plugin --profile desktop add dsh-think-speed`.
Atveriet argumentācijas modeļa meniju, lai redzētu slīpmašīnu un ātruma rindu; konfigurējiet Ultra lielumu/precizitāti apakšējā lodziņā vairāk → Grupu diskusija.
Brīvajai secinājuma līnijai ir nepieciešams vietējais Bun Windows (`~/.bun/bin/bun.exe`), neatsākot DSH.

## Prasības

DeepSeek Harness darba pults un modelis, kas atbalsta sapratnes centienus; vietējā Bun izvēles kārtā bezmaksas dalībnieka līnija.

## Piezīmes

- ātruma izvēle nesūta OpenAI service_tier (DSH adapteram nav šāda lauka); Super Fast ierobežo rīkus, tāpēc nomainiet atpakaļ failu lasīšanai vai shell komandām.
- Pieņemts no Microqian2th/dsh-codex-effort-slider (MIT).

## Licences & Kredīti

[MIT](../../../LICENSE); augšup Microqian2th/dsh-codex-effort-slider ir MIT.

---

Vairāk informācijas, ekrāna attēlus un pilnu dokumentāciju [Vispārējais vienkāršots ķīniešu skaitlis](../../../README.md)

