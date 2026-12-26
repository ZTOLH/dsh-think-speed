[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH uchun Fikrlash va Tezlik Boshqaruvi

DeepSeek Harness model tanlagichiga bevosita oʻrnatilgan ChatGPT uslubidagi fikrlash chuqurligi va tezlik boshqaruvi. Microqian2th/dsh-codex-effort-slider (MIT) dan moslashtirilgan, fikrlash surgisi va DOM koʻprigi saqlangan, soʻrovlarni haqiqatan oʻzgartiradigan tezlik darajalari va Ultra guruh muhokamasi qoʻshilgan.

## Asosiy xususiyatlar

- Fikrlash surgisi rasmiy menyudagi reasoning.efforts soni va defaultEffort ni aks ettiradi; modelda fikrlash boʻlmasa hech narsa kiritilmaydi (fail-open)
- Toʻrt haqiqiy tezlik darajasi: Standard, Fast (bir daraja past + vosita eslatmalari), Super Fast (eng past + vositalar write/web_search/web_fetch bilan cheklangan), Ultra (guruh muhokamasi)
- v1.10 dan Ultra guruh muhokamasini majburiy qoʻllaydi: Lead rollarni taqsimlaydi → aʼzolar parallel javob beradi → joriy model umumlashtiradi; aʼzo koʻrinishlari yigʻiladigan fikrlashda qoladi
- Baza darajasi ketma-ket oʻsishning oldini oladi; qoʻlda sudrash tezlikni Standard ga qaytaradi; muvaffaqiyatsiz aʼzolar cooldown hisobi bilan almashtiriladi va rasmiy oqimga zaxira oʻtish mavjud

## Tez boshlash

`dsh-think-speed` ni DSH plagin panelidan oʻrnating yoki `dsh plugin --profile desktop add dsh-think-speed` buyrugʻidan foydalaning.
Fikrlashni qoʻllab-quvvatlaydigan model menyusini ochib surgi va tezlik qatorini koʻring; Ultra hajmi/aniqligini yon panel More → Group Discussion da sozlang.
Bepul xulosa chiqarish yoʻli uchun Windows da mahalliy Bun (`~/.bun/bin/bun.exe`) kerak, DSH ni qayta ishga tushirmasdan.

## Tizim talablari

DeepSeek Harness Desktop va fikrlash harakatini qoʻllab-quvvatlaydigan model; bepul aʼzo yoʻli uchun mahalliy Bun ixtiyoriy.

## Izohlar

- Tezlik tanlash OpenAI service_tier yubormaydi (DSH adapterida bu maydon yoʻq); Super Fast vositalarni cheklaydi, shuning uchun fayl oʻqish yoki shell buyruqlari uchun ortga qayting.
- Microqian2th/dsh-codex-effort-slider (MIT) dan moslashtirilgan.

## Litsenziya va eʼtirof

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](../../../README.md)

