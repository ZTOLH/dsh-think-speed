[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed ⁇ Reasoning & Speed Controls bakeng sa DSH

ChatGPT-mokhoa oa ho nahana botebo le lebelo laola kenngoa ka ho toba DeepSeek Harness ea mohlala picker. Ikamahanya le maemo ho tloha Microqian2th/dsh-codex-boikitlaetso ba-slider (MIT), a boloka mabaka a eona slider le DOM borokho ha a ntse a phaella ka lebelo maemo hore hlile fetola dikopo mmoho Ultra sehlopha puisano.

## Likarolo

- Ho beha mabaka slider bonahatsa semmuso menu ya ho beha mabaka. boiteko ba bala le defaultEffort; ha ho na ente ha ea mohlala e se nang ho beha mabaka (ho hlōleha-bulehileng)
- Maemo a mane a lebelo la 'nete: Standard, Fast (boiteko bo le bong bo tlase + likhopotso tsa sesebelisoa), Super Fast (boikitlaetso bo tlase ka ho fetesisa + lisebelisoa tse thibetsoeng ho ngola / web_search / web_fetch), Ultra (puisano ea sehlopha)
- Ho tloha ha v1.10 Ultra e qobella puisano ea sehlopha: Moeta-pele o fana ka mesebetsi → litho li araba ka ho tšoanang → mohlala oa hona joale oa kopanya; maikutlo a setho a lula mohopolong o senyehang
- Baseline boiteko ba thibela ratcheting; pukwanana sekwahelo hula resets lebelo ho Standard; litho hlōlehileng li nkeloa sebaka le cooldown-tracked, ka fallback ho molapo ea molao

## Qala ka Potlako

Kenya `dsh-think-speed` ho tswa ho DSH plugin phanele kapa `dsh plugin --profile desktop add dsh-think-speed`.
Bula menu ea mohlala e nang le matla a ho beha mabaka ho bona mola oa sekwahelo le lebelo; hlophisa boholo ba Ultra / ho nepahala tlasa sidebar More → Puisano ea Sehlopha.
Tsela ea mahala e hloka Bun sebakeng sa Windows (`~/.bun/bin/bun.exe`), ntle le ho qala DSH hape.

## Litlhoko

Desktop ea DeepSeek Harness le mohlala o tšehetsang boiteko ba ho beha mabaka; Bun ea lehae e ikhethileng bakeng sa setho sa mahala.

## Litokomane

- Khetho ea lebelo ha e romelle OpenAI service_tier (adapter ea DSH ha e na tšimo e joalo); Super Fast e thibela lisebelisoa, kahoo khutlisetsa morao bakeng sa ho bala lifaele kapa litaelo tsa shell.
- E nkiloe ho Microqian2th/dsh-codex-effort-slider (MIT).

## Laesense & Likoloto

[MIT](../../../LICENSE); ka holimo Microqian2th/dsh-codex-effort-slider ke MIT.

---

Bakeng sa lintlha tse eketsehileng, litšoantšo tsa skrini le litokomane tse feletseng, sheba [README e Feletseng ea Sechaena se Bonolo](../../../README.md)

