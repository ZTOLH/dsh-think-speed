[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · **فارسی (ایران)** · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · [עברית](README.he.md) · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — کنترل Reasoning و سرعت برای DSH

کنترل عمق تفکر و سرعت به سبک ChatGPT که مستقیماً در انتخابگر مدل DeepSeek Harness جای گرفته است. اقتباس‌شده از Microqian2th/dsh-codex-effort-slider (MIT) با حفظ لغزنده reasoning و پل DOM، به‌علاوه سطوح سرعتی که واقعاً درخواست را تغییر می‌دهند و بحث گروهی Ultra.

## ویژگی‌های اصلی

- لغزنده reasoning شمار reasoning.efforts و defaultEffort منوی رسمی را بازتاب می‌دهد؛ بدون تزریق وقتی مدل reasoning ندارد (fail-open)
- چهار سطح سرعت واقعی: Standard، Fast (یک effort کمتر + یادآوری ابزارها)، Super Fast (کمترین effort + ابزارها محدود به write/web_search/web_fetch)، Ultra (بحث گروهی)
- از v1.10 Ultra بحث گروهی را الزامی می‌کند: Lead نقش‌ها را تقسیم می‌کند → اعضا موازی پاسخ می‌دهند → مدل فعلی ترکیب می‌کند؛ دیدگاه اعضا در reasoning جمع‌شونده باقی می‌ماند
- effort پایه از بالا رفتن تدریجی جلوگیری می‌کند؛ کشیدن دستی لغزنده سرعت را به Standard بازمی‌گرداند؛ اعضای ناموفق جایگزین و دوره خنک‌شدن پیگیری می‌شود، همراه با بازگشت به جریان رسمی

## شروع سریع

`dsh-think-speed` را از پنل افزونه DSH نصب کنید یا `dsh plugin --profile desktop add dsh-think-speed` را اجرا نمایید.
منوی مدل دارای reasoning را باز کنید تا لغزنده و ردیف سرعت دیده شود؛ تعداد/دقت Ultra را در نوارکنار More → Group Discussion تنظیم کنید.
مسیر استنتاج رایگان در ویندوز به Bun محلی نیاز دارد (`~/.bun/bin/bun.exe`)، بدون راه‌اندازی مجدد DSH.

## نیازمندی‌های سیستم

DeepSeek Harness رومیزی و مدل پشتیبان reasoning efforts؛ Bun محلی اختیاری برای مسیر عضو رایگان.

## نکات

- انتخاب سرعت OpenAI service_tier ارسال نمی‌کند (میدانی در مبدل DSH وجود ندارد)؛ Super Fast ابزارها را محدود می‌کند، بنابراین برای خواندن فایل یا فرمان shell به حالت پیشین برگردید.
- اقتباس از Microqian2th/dsh-codex-effort-slider (MIT).

## مجوز و مشارکت‌کنندگان

[MIT](LICENSE); بالادست Microqian2th/dsh-codex-effort-slider MIT است.

---

برای جزئیات کامل، تصاویر و نکات فنی به [مستندات کامل چینی](README.md)

