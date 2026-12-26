[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Sababta & Xawaaraha xawaaraha ee DSH

ChatGPT-style fikirka qoto dheer iyo xawaaraha xakamaynta si toos ah ugu rakibay DeepSeek Harness model picker. Adapted ka Microqian2th / dsh-codex-effort-slider (MIT), haysta ay dhaleeceyn iyo DOM bridge halka ku daraya heerarka xawaaraha in dhab ahaantii beddelaya codsiyada iyo wada hadal koox Ultra.

## Muuqaalada

- Qalabka lagu dhigo mid la isku xigtay wuxuu ka tarjumayaa fikirka menu-ga rasmiga ah. dadaalka waxaa loo tiriyaa iyo defaultAkhrigan; ma jiro wax durugsan marka qaabka uusan jirin sabab (aan la furin)
- Afar heer oo xawaare dhab ah: Standard, Fast (hal dadaal ka yar + xusuusin qalab), Super Fast (dadaalka ugu hooseeya + qalabka lagu xaddido qoraalka / web_search/web_fetch), Ultra (gala hadal kooxda)
- Tan iyo markii v1.10 Ultra ay fulisay wada hadal koox: Lead waxay u qoondeysaa doorashooyin → xubnaha ka jawaabaya si siman → model hadda synthesizes; aragtida xubnaha sii joogaan in fikirka la isku duubnaado
- dadaalka aasaasiga ah ayaa ka hortagaya in la dhigo; dhaqdhaqaaqa jiidashada ee gacanta lagu soo celiyo xawaaraha caadiga ah; xubnaha guuldareystay waa la beddelaa oo waxaa la raacaa qaboojinta, iyadoo dib loo celinayo qulqulka rasmiga ah

## Bilowga degdegga ah

Ku rakib `dsh-think-speed` ka guddiga DSH plugin ama `dsh plugin --profile desktop add dsh-think-speed`.
Fur menu-ka qaabka lagu furo si aad u aragto barta jiidashada iyo xawaaraha; qaabeynta cabirka / saxnaanta Ultra ee ku yaal sidebar More → Wadahadalka Kooxda.
Wadada soo jeedinta bilaashka ah waxay u baahan tahay Bun maxalli ah Windows (`~/.bun/bin/bun.exe`), iyada oo aan dib loo bilaabin DSH.

## Shuruudaha

DeepSeek Harness desktop iyo qaab taageera dadaallada fikirka; Bun maxalliga ah ikhtiyaari ah ee xubin xor ah.

## Xogta

- Xulashada xawaaraha ma dirto OpenAI service_tier (adapter DSH ma laha aag noocaas ah); Super Fast waxay xaddideysaa aaladaha, sidaa darteed dib u beddela akhriska faylasha ama amarrada shell.
- Waxaa laga beddelay Microqian2th/dsh-codex-effort-slider (MIT).

## Liisanka & Lacagta

[MIT](../../../LICENSE); kor u socota Microqian2th / dsh-codex-effort-slider waa MIT.

---

Wixii faahfaahin dheeraad ah, sawirada shaashadda iyo dukumiintiyada buuxa ka eeg [QAADDIIQKA Shiinaha oo Fududahay](../../../README.md)

