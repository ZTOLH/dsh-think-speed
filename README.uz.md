[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · **Oʻzbekcha** · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT.

---

Batafsil maʼlumot, ekran tasvirlari va texnik izohlar uchun qarang [Toʻliq Xitoy hujjatlari](README.md)

