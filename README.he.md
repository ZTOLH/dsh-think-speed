[简体中文](README.md) · [English](README.en.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [اردو](README.ur.md) · [Nigerian Pidgin](README.pcm.md) · [مصرى](README.ar.md) · [मराठी](README.mr.md) · [Tiếng Việt](README.vi.md) · [తెలుగు](README.te.md) · [Kiswahili](README.sw.md) · [Hausa](README.ha.md) · [Türkçe](README.tr.md) · [لہندا پنجابی](README.pa.md) · [தமிழ்](README.ta.md) · [粵語](README.yue.md) · [吳語](README.wuu.md) · [فارسی (ایران)](README.fa.md) · [ไทย](README.th.md) · [ગુજરાતી](README.gu.md) · [ಕನ್ನಡ](README.kn.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Svenska](README.sv.md) · [Dansk](README.da.md) · [Suomi](README.fi.md) · [Norsk bokmål](README.nb.md) · [Ελληνικά](README.el.md) · **עברית** · [Română](README.ro.md) · [Magyar](README.hu.md) · [Български](README.bg.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.tl.md) · [မြန်မာဘာသာ](README.my.md) · [ភាសាខ្មែរ](README.km.md) · [नेपाली](README.ne.md) · [മലയാളം](README.ml.md) · [Azərbaycan](README.az.md) · [Oʻzbekcha](README.uz.md) · [繁體中文](README.zh-TW.md)

# dsh-think-speed — בקרת חשיבה ומהירות עבור DSH

בקרת עומק חשיבה ומהירות בסגנון ChatGPT, מוטמעת ישירות בבוחר המודלים של DeepSeek Harness. הותאמה מ־Microqian2th/dsh-codex-effort-slider (MIT) תוך שמירה על מחוון החשיבה וגשר ה־DOM, בתוספת רמות מהירות שמשנות בקשות בפועל ודיון קבוצתי Ultra.

## תכונות עיקריות

- מחוון החשיבה משקף את מספר reasoning.efforts ואת defaultEffort מהתפריט הרשמי; ללא הזרקה כשהמודל אינו חושב (fail-open)
- ארבע רמות מהירות ממשיות: Standard, Fast (רמה אחת נמוכה יותר + תזכורות כלים), Super Fast (הרמה הנמוכה ביותר + כלים מוגבלים ל־write/web_search/web_fetch), Ultra (דיון קבוצתי)
- החל מ־v1.10 Ultra אוכף דיון קבוצתי: Lead מקצה תפקידים → חברים עונים במקביל → המודל הנוכחי מסכם; תצוגות החברים נשארות בחשיבה מתקפלת
- רמת בסיס מונעת הסלמה; גרירה ידנית מאפסת מהירות ל־Standard; חברים שנכשלו מוחלפים עם מעקב cooldown וגיבוי לזרם הרשמי

## התחלה מהירה

התקינו את `dsh-think-speed` מלוח התוספים של DSH או באמצעות `dsh plugin --profile desktop add dsh-think-speed`.
פתחו תפריט של מודל עם תמיכת חשיבה לצפייה במחוון ובשורת המהירות; הגדירו גודל/דיוק של Ultra בסרגל הצד עוד → דיון קבוצתי.
נתיב ההסקה החינמי דורש Bun מקומי ב־Windows (`~/.bun/bin/bun.exe`), ללא הפעלה מחדש של DSH.

## דרישות מערכת

DeepSeek Harness Desktop ומודל התומך בעוצמת חשיבה; Bun מקומי אופציונלי לנתיב חברים חינמי.

## הערות

- בחירת המהירות אינה שולחת OpenAI service_tier (מתאם DSH אינו מכיל שדה זה); Super Fast מגביל כלים, לכן חזרו אחורה לקריאת קבצים או פקודות מעטפת.
- הותאמה מ־Microqian2th/dsh-codex-effort-slider (MIT).

## רישיון וקרדיטים

[MIT](LICENSE); ה־upstream Microqian2th/dsh-codex-effort-slider הוא MIT.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](README.md)

