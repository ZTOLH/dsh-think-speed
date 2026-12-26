[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Українська** · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — Керування міркуванням і швидкістю для DSH

Керування глибиною мислення та швидкістю у стилі ChatGPT, вбудоване безпосередньо у вибір моделі DeepSeek Harness. Адаптовано з Microqian2th/dsh-codex-effort-slider (MIT) із збереженням повзунка міркувань і DOM-моста, додано рівні швидкості, що реально змінюють запити, та групову дискусію Ultra.

## Ключові можливості

- Повзунок міркувань відображає кількість reasoning.efforts і defaultEffort з офіційного меню; без впорскування, якщо модель не міркує (fail-open)
- Чотири реальні рівні швидкості: Standard, Fast (рівень нижче + нагадування про інструменти), Super Fast (найнижчий рівень + інструменти обмежено до write/web_search/web_fetch), Ultra (групова дискусія)
- З v1.10 Ultra вимагає групову дискусію: Lead розподіляє ролі → учасники відповідають паралельно → поточна модель узагальнює; подання учасників залишається в згорнутому міркуванні
- Базовий рівень запобігає ескалації; ручне перетягування скидає швидкість до Standard; невдалі учасники замінюються з обліком cooldown і резервом до офіційного потоку

## Швидкий старт

Встановіть `dsh-think-speed` із панелі плаґінів DSH або командою `dsh plugin --profile desktop add dsh-think-speed`.
Відкрийте меню моделі з підтримкою міркувань, щоб побачити повзунок і ряд швидкості; налаштуйте розмір/точність Ultra у панелі Додатково → Групова дискусія.
Безкоштовний канал інференції потребує локального Bun у Windows (`~/.bun/bin/bun.exe`), без перезапуску DSH.

## Системні вимоги

DeepSeek Harness Desktop і модель із підтримкою рівнів міркувань; локальний Bun необов'язковий для безкоштовного каналу учасників.

## Примітки

- Вибір швидкості не надсилає OpenAI service_tier (адаптер DSH не має цього поля); Super Fast обмежує інструменти, тому перемикайтесь назад для читання файлів чи команд оболонки.
- Адаптовано з Microqian2th/dsh-codex-effort-slider (MIT).

## Ліцензія та авторство

[MIT](LICENSE); upstream Microqian2th/dsh-codex-effort-slider — MIT.

---

Усі деталі, скріншоти та технічні примітки див. у [Повна документація китайською](README.md)

