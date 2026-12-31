[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-nahana-speed - Ho Bea Mabaka le Litaolo tsa Lebelo bakeng sa DSH

ChatGPT-style ho nahana botebo le lebelo laola embedded ka kotloloho ka DeepSeek Harness ea mohlala picker. E fetotsoe ho tloha Microqian2th / dash-codex-boiteko-slider (MIT), boloka mabaka a eona a thellang le borokho ba DOM ha e ntse e eketsa maemo a lebelo a hlileng a fetolang likopo hammoho le puisano ea sehlopha sa Ultra.

## Likarolo

- Ho beha mabaka slider bonahatsa semmuso menu ya ho beha mabaka.boiteko ba bala le defaultEffort; ha ente ha ea mohlala e hloka ho beha mabaka (ho hlōleha-bulehileng)
- Maemo a mane a lebelo la 'nete: Standard, Fast (boiteko bo le bong bo tlase + likhopotso tsa sesebelisoa), Super Fast (boikitlaetso bo tlase ka ho fetesisa + lisebelisoa tse thibetsoeng ho ngola / web_search / web_fetch), Ultra (puisano ea sehlopha)
- Ho tloha ka v1.10 Ultra e qobella puisano ea sehlopha: Moeta-pele o fana ka mesebetsi → litho li araba ka ho tšoanang → mohlala oa hona joale oa kopanya; maikutlo a setho a lula mohopolong o senyehang
- Baseline boiteko ba thibela ratcheting; pukwanana sekwahelo hula resets lebelo ho Standard; litho hlōlehileng li nkeloa sebaka le cooldown-tracked, ka fallback ho molapo ea molao

## Qala ka Potlako

Kenya `dsh-think-speed` ho tswa ho DSH plugin phanele kapa `dsh plugin --profile desktop add dsh-think-speed`.
Bula menu ea mohlala e nang le mabaka ho bona mola oa sekwahelo le lebelo; hlophisa boholo ba Ultra / ho nepahala ka tlase ho sidebar More → Puisano ea Sehlopha.
Tsela ea ho etsa liqeto e hloka Bun ea sebakeng seo Windows (`~/.bun/bin/bun.exe`), ntle le ho qala DSH hape.

## Litlhoko

DeepSeek Harness desktop le mohlala o tšehetsang boiteko ba ho beha mabaka; Bun ea lehae e ikhethela bakeng sa setho sa mahala.

## Litokomane

- Khetho ea lebelo ha e romelle OpenAI service_tier (adapter ea DSH ha e na tšimo e joalo); Super Fast e thibela lisebelisoa, kahoo khutlisetsa morao bakeng sa ho bala lifaele kapa litaelo tsa shell.
- E nkiloe ho Microqian2th/dsh-codex-effort-slider (MIT).

## Laesense & Likoloto

[MIT]{LICENSE}); ka holimo ho Microqian2th/dsh-codex-effort-slider ke MIT.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

