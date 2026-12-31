[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Ukuqiqa kunye noLawulo lwesantya seDSH

I-ChatGPT-style yokucinga ubunzulu kunye nolawulo lwesantya olubekwe ngqo kwi-DeepSeek Harness model picker. Iguqulwe ukusuka kwiMicroqian2th/dsh-codex-effort-slider (MIT), igcina isilayidi sayo sokuqiqa kunye neDOM bridge ngelixa yongeza amanqanaba esantya atshintsha ngokwenene izicelo kunye nengxoxo yeqela le-Ultra.

## Iimpawu

- Isilayida sokuqiqa sibonisa ukuqiqa kwemenyu esemthethweni. imizamo ibalwa kwaye i-defaultEffort; akukho ngenaliti xa imodeli ingenasizathu (isiphene esivulekileyo)
- Amanyathelo amane okukhawulezisa okwenyani: Umgangatho, Ngokukhawuleza (umzamo omnye ongaphantsi + izikhumbuzo zesixhobo), Super Fast (umzamo omncinci + izixhobo ezinqunyelwe ukubhala / web_search / web_fetch), Ultra (ingxoxo yeqela)
- Ukusukela kwi-v1.10 i-Ultra inyanzelisa ingxoxo yeqela: Ukukhokela kunika iindima → amalungu aphendula ngaxeshanye → imodeli yangoku iyadibanisa; izimvo zamalungu zihlala kwingcinga enokudityaniswa
- Umgca osisiseko uthintela i-ratcheting; isilayidi sokuhambisa ngesandla sibuyisela isantya kwiMigangatho; amalungu asileleyo atshintshiwe kwaye apholisiwe, kunye nokubuyela umva kumjelo osemthethweni

## Qalisa Ngokukhawuleza

Faka `dsh-think-speed` kwiphaneli ye-plugin ye-DSH okanye `dsh plugin --profile desktop add dsh-think-speed`.
Vula imenyu yemodeli ekwaziyo ukuqiqa ukuze ubone isilayidi kunye nomqolo wesantya; lungisa ubungakanani / ukuchaneka kwe-Ultra phantsi kwebar esecaleni Okuninzi → Ingxoxo yeqela.
I-free inference lane ifuna iBun yasekuhlaleni kwiWindows (`~/.bun/bin/bun.exe`), ngaphandle kokuqalisa kwakhona iDSH.

## Iimfuno

Idesktop ye-DeepSeek Harness kunye nemodeli exhasa iinzame zokuqiqa; iBun yendawo enokukhethwayo kwileni yelungu lasimahla.

## Amanqaku

- Ukukhetha isantya akuthumeli i-OpenAI service_tier (i-adaptha ye-DSH ayinayo loo ndawo); Ngokukhawuleza kakhulu kuthintela izixhobo, ke tshintshela umva kwiifayile ezifundwayo okanye imiyalelo yegobolondo.
- Ukulungiswa kwi-Microqian2th/dsh-codex-effort-slider (MIT).

## Iilayisensi & iikhredithi

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider yi MIT.

---

Ukuze ufumane iinkcukacha ezingakumbi, imifanekiso yesikrini kunye namaxwebhu apheleleyo, bona [INDLELA Yokufunda IsiTshayina EYONKE](../../../README.md)

