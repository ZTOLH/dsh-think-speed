[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **Русский** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — управление глубиной и скоростью мышления DSH

Элементы «глубина размышлений + скорость» в стиле ChatGPT прямо в выборе моделей DeepSeek Harness. Адаптация Microqian2th/dsh-codex-effort-slider (MIT): сохранены ползунок и DOM-мост, добавлены уровни скорости, реально влияющие на запрос, и режим Ultra с групповым обсуждением.

## Ключевые возможности

- Ползунок точно повторяет список reasoning.efforts и defaultEffort официального меню; для моделей без рассуждений не внедряется (fail-open)
- Четыре действующих уровня скорости: Стандарт, Быстро (на уровень ниже + напоминания об инструментах), Сверхбыстро (минимум + только write/web_search/web_fetch), Ultra (групповое обсуждение)
- С v1.10 Ultra принудительно запускает обсуждение: Lead распределяет роли → участники отвечают параллельно → текущая модель синтезирует; мнения скрыты в сворачиваемом блоке рассуждений
- Базовая ступень защищает от постепенного понижения; ручное перетаскивание возвращает Стандарт; подмена упавших участников, кулдаун и возврат к официальному потоку

## Быстрый старт

Установите `dsh-think-speed` через панель плагинов DSH или `dsh plugin --profile desktop add dsh-think-speed`.
Откройте меню модели с поддержкой рассуждений: ползунок и строка скорости появятся там. Размер/точность Ultra — в боковой панели «Ещё → Групповое обсуждение».
Для бесплатного канала нужен локальный Bun (Windows: `~/.bun/bin/bun.exe`), перезапуск DSH не требуется.

## Требования

DeepSeek Harness Desktop и модель с поддержкой уровней рассуждений; локальный Bun опционален для бесплатных участников.

## Примечания

- Выбор скорости не отправляет OpenAI service_tier (в адаптере DSH такого поля нет); Сверхбыстро ограничивает набор инструментов — для чтения файлов и команд вернитесь к Стандарту/Быстро.
- Адаптация Microqian2th/dsh-codex-effort-slider (MIT).

## Лицензия и авторство

[MIT](LICENSE); апстрим Microqian2th/dsh-codex-effort-slider — MIT.

---

Полные детали, скриншоты и технические заметки см. в [Полная документация на китайском](README.md)
