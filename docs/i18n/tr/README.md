[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — DSH için Reasoning ve Hız Kontrolleri

DeepSeek Harness model seçicisine doğrudan gömülü ChatGPT tarzı düşünme derinliği ve hız kontrolleri. Microqian2th/dsh-codex-effort-slider (MIT)'ten uyarlanmıştır; reasoning kaydırıcısı ve DOM köprüsü korunmuş, istekleri gerçekten değiştiren hız düzeyleri ve Ultra grup tartışması eklenmiştir.

## Ana Özellikler

- Reasoning kaydırıcısı resmi menünün reasoning.efforts sayısını ve defaultEffort değerini yansıtır; modelde reasoning yoksa enjeksiyon yapılmaz (fail-open)
- Dört gerçek hız düzeyi: Standard, Fast (bir effort daha düşük + araç hatırlatmaları), Super Fast (en düşük effort + araçlar write/web_search/web_fetch ile sınırlı), Ultra (grup tartışması)
- v1.10'dan itibaren Ultra grup tartışmasını zorunlu kılar: Lead roller dağıtır → üyeler paralel yanıt verir → mevcut model sentezler; üye görünümleri katlanabilir reasoning içinde kalır
- Taban effort kademeli artışı engeller; kaydırıcıyı elle sürüklemek hızı Standard'a döndürür; başarısız üyeler değiştirilir ve bekleme süresi izlenir, resmi akışa geri dönüş ile

## Hızlı Başlangıç

`dsh-think-speed` aracını DSH eklenti panelinden kurun veya `dsh plugin --profile desktop add dsh-think-speed` komutunu çalıştırın.
Reasoning destekleyen bir model menüsünü açın: kaydırıcı ve hız satırı görünür; Ultra sayı/hassasiyetini kenar çubuğundaki More → Group Discussion bölümünden ayarlayın.
Ücretsiz çıkarım hattı Windows'ta yerel Bun gerektirir (`~/.bun/bin/bun.exe`), DSH'yi yeniden başlatmaya gerek yoktur.

## Sistem Gereksinimleri

DeepSeek Harness masaüstü ve reasoning efforts destekleyen model; ücretsiz üye hattı için isteğe bağlı yerel Bun.

## Notlar

- Hız seçimi OpenAI service_tier göndermez (DSH uyarlayıcısında böyle bir alan yoktur); Super Fast araçları kısıtlar, dosya okuma veya kabuk komutu için geri geçiş yapın.
- Microqian2th/dsh-codex-effort-slider (MIT)'ten uyarlanmıştır.

## Lisans ve Katkılar

[MIT](../../../LICENSE); üst proje Microqian2th/dsh-codex-effort-slider MIT'dir.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](../../../README.md)

