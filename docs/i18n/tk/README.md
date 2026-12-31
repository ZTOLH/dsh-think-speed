[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH üçün mənfiyyət və sürət nəzəriyyatı

ChatGPT-stilində mənfiyyət və sürət nəzəriyyatı DeepSeek Harness model seçici içində doğrudan yerləşdirilir. Microqian2th/dsh-codex-effort-slider (MIT)dan əsaslanır, mənfiyyət slider və DOM köməkçisi saxlanılır və sürət səviyyələri əlavə edilir ki, onlar istifadə etdiyi reqestləri dəyişdirsin və Ultra qrup müzakirəsini əlavə edin.

## Öňki aýratynlyklar

- Mənfiyyət slider, ofisial menyunun mənfiyyət.efforts sayını və defaultEffort-ni tək bir nöqtədə nəzərdə tutur; model mənfiyyətini təmin etməyən haldaysa (qeyri-çalışma) daxil olmur.
- Dörd real sürət səviyyəsi: Standart, Hızlı (bir əməliyyat aşağı + əməliyyat qaydaları), Super Hızlı (en aşağı əməliyyat + yazma/WEB_axtarış/WEB_çəkilməyə məhdudlaşdırılmış), Ultra (qrup müzakirəsi)
- v1.10-dan sonra Ultra qrup müzakirəsini tələb edir: Başqa tərəf rolü təyin edir → üzvlər paralel şəkildə cavab verir → hazır model ümumiyyətləri birləşdirir; üzv görənləri qısa qurulmuş mənfiyyət əməliyyatında qalır.
- Asosiyat əməliyyatı, tək bir əməliyyatı artırmağa imkan vermir; eləcə də, eləcə sliderın təsiri ilə sürət Standart-a qaytarılır; qeyri-çalışan üzvlər yerinə yetirilir və əməliyyat zamanı qaydaları təyin edilir, ofisial akşamla əvəz olunur.

## Tizden başlamak

DSH plugin panalından yoki `dsh plugin --profile desktop add dsh-think-speed`-dən `dsh-think-speed` yüklənin.
Tətbiq edilən model menyusuna baxmağın, sliderni və sürət sırasını görə: "Daha çox" qruplaşdırmada "Guruh Sozlaşması" → "Guruh Sozlaşması" üzrə Ultra ölçüsü/üçün təsirli olmaq üçün təyin edin.
Sürətli tətbiq yolu Windows üçün yerli Bun (`~/.bun/bin/bun.exe`) əlaqəsindədir, DSH yenidən başlamadan keçirilir.

## Çykgytlar

DeepSeek Harness istifadəçi və tətbiq edilən model tətbiq edilir; yerli Bun yerinə yetirilməsi beşli üsul üçün məlumat verilir.

## Ýapyklamalar

- Sürət seçimi OpenAI service_tier (DSH adapterında bu sahə yoxdur) göndərmir; Super Fast əməliyyatları qısdır, fayllar və shell komandalar üçün geri dövüş üçün dəyişdirin.
- Microqian2th/dsh-codex-effort-slider (MIT) köməkçisindən adaptasiya edildi.

## Lisans we kreditler

[MIT](../../../LICENSE); Microqian2th/dsh-codex-effort-slider üstünə qoyulmuş versiya MIT ilə təyin edilir.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

