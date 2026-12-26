[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · **Azərbaycan** · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — DSH üçün Əql və Sürət İdarəsi

DeepSeek Harness model seçicisina birbaşa yerləşdirilmiş ChatGPT üslubunda düşünmə dərinliyi və sürət idarəsi. Microqian2th/dsh-codex-effort-slider (MIT)-dən uyğunlaşdırılıb, əql sürgüsü və DOM körpüsü qorunur, sorğuları həqiqətən dəyişən sürət səviyyələri və Ultra qrup müzakirəsi əlavə edilib.

## Əsas Xüsusiyyətlər

- Əql sürgüsü rəsmi menüdəki reasoning.efforts sayını və defaultEffort-u əks etdirir; modeldə əql yoxdursa heç nə yeritmir (fail-open)
- Dörd həqiqi sürət səviyyəsi: Standard, Fast (bir səviyyə aşağı + alət xatırlatmaları), Super Fast (ən aşağı səviyyə + alətlər write/web_search/web_fetch ilə məhdud), Ultra (qrup müzakirəsi)
- v1.10-dan Ultra qrup müzakirəsini tətbiq edir: Lead rolları bölüşdürür → üzvlər paralel cavab verir → cari model ümumiləşdirir; üzv görünüşləri yığıla bilən əql bölməsində qalır
- Baza səviyyəsi tədricən artmanı önləyir; əl ilə sürükləmə sürəti Standard-a qaytarır; uğursuz üzvlər cooldown qeydi ilə əvəz olunur və rəsmi axına ehtiyat keçidi var

## Sürətli Başlanğıc

`dsh-think-speed` paketini DSH plaqin panelindən quraşdırın və ya `dsh plugin --profile desktop add dsh-think-speed` əmrindən istifadə edin.
Əql dəstəyi olan model menüsünü açıb sürgünü və sürət sırasını görün; Ultra ölçüsü/dəqiqliyini yan panel More → Group Discussion-də tənzimləyin.
Pulsuz çıxarış xətti üçün Windows-da yerli Bun (`~/.bun/bin/bun.exe`) tələb olunur, DSH-ni yenidən başlatmadan.

## Sistem Tələbləri

DeepSeek Harness Desktop və əql səviyyələrini dəstəkləyən model; pulsuz üzv xətti üçün yerli Bun istəyə bağlıdır.

## Qeydlər

- Sürət seçimi OpenAI service_tier göndərmir (DSH adapterində bu sahə yoxdur); Super Fast alətləri məhdudlaşdırır, ona görə fayl oxuması və ya shell əmrləri üçün geri keçin.
- Microqian2th/dsh-codex-effort-slider (MIT)-dən uyğunlaşdırılıb.

## Lisenziya və Kreditlər

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT-dir.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](README.md)

