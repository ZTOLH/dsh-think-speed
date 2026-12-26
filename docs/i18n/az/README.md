[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); upstream Microqian2th/dsh-codex-effort-slider MIT-dir.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

