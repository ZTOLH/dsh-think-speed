[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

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

[MIT](../../../LICENSE); ה־upstream Microqian2th/dsh-codex-effort-slider הוא MIT.

---

לכל הפרטים, צילומי מסך והערות טכניות ראו ב [תיעוד מלא בסינית](../../../README.md)

