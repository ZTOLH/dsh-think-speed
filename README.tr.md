[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · **Türkçe** · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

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

[MIT](LICENSE); üst proje Microqian2th/dsh-codex-effort-slider MIT'dir.

---

Tüm ayrıntılar, ekran görüntüleri ve teknik notlar için bkz. [Tam Çince Belgeler](README.md)

