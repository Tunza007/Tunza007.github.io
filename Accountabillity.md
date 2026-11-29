---
title: Accountability
---

# Accountability

## คำนิยามจาก CISSP
- Accountability ensures that account management has assurance that only authorized users are accessing the system and using it properly.

## คำนิยามจากแหล่งอื่น
- **NIST** (National Institute of Standards and Technology)
- The security goal that generates the requirement for actions of an entity to be traced uniquely to that entity.

## การแปลความหมายด้วย GenAI
แปลโดยใช้ Claude และ ChatGPT

### 1. Claude
- **CISSP:** Accountability คือการทำให้ฝ่ายบริหารจัดการบัญชีผู้ใช้มั่นใจได้ว่า มีเฉพาะผู้ใช้ที่ได้รับอนุญาตเท่านั้นที่เข้าถึงระบบ และใช้งานระบบอย่างถูกต้อง
- **NIST:** เป้าหมายด้านความมั่นคงปลอดภัยที่ทำให้เกิดข้อกำหนดว่า การกระทำของแต่ละ entity ต้องสามารถสืบย้อนกลับไปยัง entity นั้นได้อย่างเฉพาะเจาะจง

### 2. ChatGPT
- **CISSP:** CISSP: Accountability คือความสามารถในการตรวจสอบและระบุความรับผิดชอบ ซึ่งช่วยให้ฝ่ายบริหารจัดการบัญชีผู้ใช้ (Account Management) มั่นใจได้ว่า มีเพียงผู้ใช้ที่ได้รับอนุญาต (Authorized Users) เท่านั้นที่สามารถเข้าถึงระบบและใช้งานระบบได้อย่างถูกต้องเหมาะสม
- **NIST:** NIST: Accountability คือเป้าหมายด้านความมั่นคงปลอดภัย (Security Goal) ที่กำหนดให้การกระทำของแต่ละหน่วยงานหรือบุคคล (Entity) สามารถตรวจสอบย้อนกลับและระบุได้อย่างเฉพาะเจาะจงว่าเป็นการกระทำของ Entity ใด

## ตัวอย่างในชีวิตจริง

- **Audit Log ในระบบองค์กร**
  - ระบบบันทึกว่าใคร (User ID) ทำอะไร เมื่อไร จากเครื่องไหน เช่น "user somchai ลบไฟล์ report.xlsx เวลา 14:05 จาก IP 10.0.0.12" ทำให้ตรวจสอบย้อนหลังได้ว่าใครเป็นผู้กระทำ
- **ห้ามใช้บัญชีร่วมกัน (No Shared Account)** — พนักงานทุกคนต้องมีบัญชีของตัวเอง เพราะถ้าหลายคนใช้บัญชีเดียวกันจะระบุไม่ได้ว่าใครเป็นคนทำ
- **การโอนเงินผ่าน Mobile Banking**
  - ทุกรายการต้องยืนยันตัวตนด้วย PIN หรือสแกนหน้า และธนาคารเก็บประวัติรายการไว้ ทำให้เจ้าของบัญชีปฏิเสธไม่ได้ว่าไม่ได้ทำรายการนั้น (Non-repudiation)

## แหล่งอ้างอิง
- [ISC2 CISSP Glossary – Student Guide](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [NIST Glossary – Accountability](https://csrc.nist.gov/glossary/term/accountability)
