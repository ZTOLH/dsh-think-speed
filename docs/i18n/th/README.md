[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — ควบคุม Reasoning และความเร็วสำหรับ DSH

ตัวควบคุมความลึกการคิดและความเร็วสไตล์ ChatGPT ที่ฝังอยู่ในตัวเลือกโมเดล DeepSeek Harness โดยตรง ดัดแปลงจาก Microqian2th/dsh-codex-effort-slider (MIT) คงแถบเลื่อน reasoning และสะพาน DOM ไว้ พร้อมเพิ่มระดับความเร็วที่เปลี่ยนคำขอจริงและการอภิปรายกลุ่ม Ultra

## ฟีเจอร์หลัก

- แถบเลื่อน reasoning สะท้อนจำนวน reasoning.efforts และ defaultEffort ของเมนูทางการ ไม่ฉีดค่าใด ๆ หากโมเดลไม่มี reasoning (fail-open)
- ระดับความเร็วที่แท้จริง 4 แบบ: Standard, Fast (ลด effort หนึ่งระดับ + เตือนเครื่องมือ), Super Fast (effort ต่ำสุด + จำกัดเครื่องมือเฉพาะ write/web_search/web_fetch), Ultra (อภิปรายกลุ่ม)
- ตั้งแต่ v1.10 Ultra บังคับอภิปรายกลุ่ม: Lead แบ่งบทบาท → สมาชิกตอบพร้อมกัน → โมเดลปัจจุบันสรุป ความเห็นสมาชิกอยู่ใน reasoning ที่ยุบได้
- effort พื้นฐานป้องกันการไต่ระดับ การลากแถบเลื่อนด้วยมือรีเซ็ตความเร็วเป็น Standard สมาชิกที่ล้มเหลวถูกเปลี่ยนและติดตาม cooldown พร้อม fallback ไปสตรีมทางการ

## เริ่มต้นอย่างรวดเร็ว

ติดตั้ง `dsh-think-speed` จากแผงปลั๊กอิน DSH หรือรัน `dsh plugin --profile desktop add dsh-think-speed`
เปิดเมนูโมเดลที่รองรับ reasoning เพื่อเห็นแถบเลื่อนและแถวความเร็ว ตั้งจำนวน/ความแม่นยำ Ultra ที่แถบด้านข้าง More → Group Discussion
ช่องทาง inference ฟรีบน Windows ต้องการ Bun ในเครื่อง (`~/.bun/bin/bun.exe`) โดยไม่ต้องรีสตาร์ท DSH

## ความต้องการของระบบ

DeepSeek Harness เดสก์ท็อปและโมเดลที่รองรับ reasoning efforts; Bun ในเครื่องเป็นตัวเลือกสำหรับช่องสมาชิกฟรี

## ข้อควรระวัง

- การเลือกความเร็วไม่ส่ง OpenAI service_tier (อะแดปเตอร์ DSH ไม่มีฟิลด์นี้) Super Fast จำกัดเครื่องมือ จึงเปลี่ยนกลับเมื่ออ่านไฟล์หรือรันคำสั่ง shell
- ดัดแปลงจาก Microqian2th/dsh-codex-effort-slider (MIT)

## ใบอนุญาตและเครดิต

[MIT](../../../LICENSE); ต้นทาง Microqian2th/dsh-codex-effort-slider เป็น MIT

---

ดูรายละเอียด ภาพหน้าจอ และหมายเหตุทางเทคนิคได้ที่ [เอกสารภาษาจีนฉบับเต็ม](../../../README.md)

