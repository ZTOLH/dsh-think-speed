[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# Dsh-think-speed ⁇ Reasoning & Speed Controls për DSH

Kontrollet e thellësisë dhe shpejtësisë të mendimit në stil ChatGPT të integruar drejtpërdrejt në zgjedhësin e modelit DeepSeek Harness. Adaptuar nga Microqian2th / dsh-codex-effort-slider (MIT), duke mbajtur rrëshqitësin e arsyetimit dhe urën DOM ndërsa shtonni nivele të shpejtësisë që vërtet ndryshojnë kërkesat plus diskutimin e grupit Ultra.

## Karakteristikat

- Shtresa e arsyetimit pasqyrohet me arsyetimin e menut zyrtar.Spërndjekjet llogariten dhe defaultFortesa; asnjë injeksion kur modeli nuk ka arsyetim (nuk është i hapur)
- Katër nivele të shpejtësisë reale: Standard, Fast (një përpjekje më pak + kujtime për mjetet), Super Fast (përpjekje më e ulët + mjete të kufizuar në shkrim/shiktim/mjetet e internetit), Ultra (diskrimin e grupeve)
- Që nga v1.10 Ultra forcohet diskutimi grup: Lead assigns roles → anëtarët përgjigjen në paralel → model aktual sintetizes; pikëpamjet e anëtarëve qëndrojnë në arsyetim kolapssible
- Përdorimi i linjës bazë parandalon rratchimin; rrëshqitja manual e rrëshqitjes së shkarkatës rikonfigurohet në shpejtësi standard; anëtarët e dështuar zëvendësohen dhe ndjekin qetësimin, me kthim në rrjedhën zyrtare

## Filloni shpejt

Instalo `dsh-think-speed` nga paneli i shtojcës DSH ose `dsh plugin --profile desktop add dsh-think-speed`.
Hapni një menu model të aftë për arsyetim për të parë rradhën e shkarkimit dhe shpejtësinë; konfiguroni madhësinë / saktësinë Ultra nën barrën anësore Më shumë → Diskusione në grup.
Linja e inferimit të lirë ka nevojë për Bun lokal në Windows (`~/.bun/bin/bun.exe`), pa rifilluar DSH.

## Kërkesat

DeepSeek Harness desktop dhe një model që mbështet përpjekjet e arsyetimit; lokal Bun optional për linjën e lirë të anëtarëve.

## Notat

- Zgjedhja e shpejtësisë nuk dërgon OpenAI service_tier (adapter DSH nuk ka një fushë të tillë); Super Fast kufizon mjetet, kështu që ktheheni përsëri për leximet e skedarëve ose urdhrat shell.
- Adaptuar nga Microqian2th/dsh-codex-effort-slider (MIT).

## Licenca & Kredite

[MIT](../../../LICENSE); sipër-shtri Microqian2th /dsh-codex-effort-slider është MIT.

---

Për më shumë detaje, fotografi të ekranit dhe dokumentim të plotë, shihni [README e plotë i Shqipërisë së Shqipshme](../../../README.md)

