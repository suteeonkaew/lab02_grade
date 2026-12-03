# Lab L2 · answers.md (TH)

ชื่อ-สกุล: นาย สุธี อ่อนแก้ว
รหัสนักศึกษา: 67114264
ลิงก์ repo: https://github.com/suteeonkaew/lab02_grade

## Q1 · ลำดับเงื่อนไข
ทำไม if ใน `gradeFor()` ต้องเรียงจาก A ลงมา? ถ้าย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก `gradeFor(85)` จะได้อะไร? และทำไมคะแนน 101 ต้อง throw แทนการคืน F?

if จะทำงานจากบนลงล่างและ return ออกจากฟังก์ชันทันทีที่เจอเงื่อนไขแรกที่เป็นจริง

ถ้าย้าย if (score >= 50) return 'D'; ขึ้นบรรทัดแรก: gradeFor(85) จะได้เกรด 'D' ทันที เพราะ 85 มากกว่า 50 โปรแกรมเลยจบการทำงานก่อนจะลงไปเช็กเกรด A

ทำไมคะแนน 101 ต้อง throw แทนการคืน F: เพราะคะแนนเต็มคือ 100 คะแนน 101 เป็นข้อมูลที่ผิดปกติ (Invalid input) การโยน RangeError ช่วยให้รู้ทันทีว่ากรอกคะแนนผิด ไม่ใช่เอาไปตีความเป็นเกรด F แบบเงียบๆ


## Q2 · null safety
ทำไม `nickname` เป็น `String?` แต่ `name` เป็น `String`? `nickname ?? name` ให้ค่าอะไรกับนักศึกษาแต่ละคนในแอปของคุณ?


เพราะนักศึกษาทุกคนต้องมีชื่อจริงเสมอ (ห้ามว่าง/ห้ามเป็น null) แต่ชื่อเล่นจะมีหรือไม่มีก็ได้ (null ได้)

## Q3 · Layout
ตอนลบ `Expanded` รอบชื่อ คุณเห็นอะไร (คัดลอกข้อความ error) และเพราะอะไร? `LayoutBuilder` ใช้ค่าอะไรเลือก Row หรือ Column และทำไมดีกว่ากำหนดความกว้างตายตัว?


เห็นแถบเตือนสีเหลืองดำคาดตรงขอบขวา พร้อมข้อความ error: A RenderFlex overflowed by XXX pixels on the right. เพราะ Row ไม่ได้จำกัดความกว้างของลูก ทำให้ชื่อยาวๆ ของ Supitcha พยายามกางออกบรรทัดเดียวจนล้นขอบจอ

LayoutBuilder ใช้ค่าอะไรเลือก Row หรือ Column และทำไมดีกว่ากำหนดความกว้างตายตัว: ใช้ค่าความกว้างพื้นที่จริงที่มีอยู่ (box.maxWidth > 600) ซึ่งดีกว่าการกำหนดความกว้างตายตัวเพราะแอปสามารถปรับหน้าตาให้พอดีกับพื้นที่จริงของทุกขนาดหน้าจอ (ทั้งมือถือแนวตั้ง แนวนอน แท็บเล็ต หรือหน้าต่างเว็บที่ถูกย่อขยาย) โดยไม่ล้นขอบ


## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
| :--- | :--- | :--- | :--- |
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | วงกลมแสดง A และคะแนนแสดง Score: 85.0 ตรงตามที่คาดหวัง |
| Boundary | แก้เป็น 80 แล้วกด r | A | วงกลมเปลี่ยนเป็น A และค่าเฉลี่ยอัปเดตเป็น 69.7 (C+) |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | วงกลมเปลี่ยนเป็น B+ และค่าเฉลี่ยอัปเดตเป็น 69.6 (C+) |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | วงกลมเปลี่ยนเป็น F และค่าเฉลี่ยอัปเดตเป็น 59.6 (D+) |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | แสดงหน้าจอ Error (จอแดง/ข้อความแจ้งเตือน `RangeError (score): Invalid value: Not in inclusive range 0..100: 101`) และเมื่อแก้กลับเป็น 85 แล้วกด r แอปกลับมาแสดงผลปกติ |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | การ์ดทั้ง 3 ใบเรียงต่อกันเป็นแนวนอนในแถวเดียว ชื่อยาวของ Supitcha ตัดขึ้นบรรทัดใหม่พอดีในกรอบการ์ด ไม่เกิด RenderFlex overflow (แถบเหลืองดำ) |
| Automated | `flutter test` | “All tests passed!” | รันคำสั่ง `flutter test` ผ่านครบทั้งหมด (ขึ้นข้อความ `All tests passed!`) |

## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)

ใช้ AI GEMINI ใช้ในการ  อธิบายคำสั่งและแก้ปัญหา Error: ช่วยอธิบายชุดคำสั่ง Flutter CLI (flutter create, flutter pub get, flutter run) และคำสั่ง Git รวมถึงช่วยวิเคราะห์สาเหตุและแก้ปัญหาตอนรันคำสั่งผิดตำแหน่งโฟลเดอร์หรือขาด flag

ทดสอบและสรุปผล: ช่วยอธิบายวิธีจำลองหน้าจอแนวนอนบน Chrome DevTools และช่วยเรียบเรียงตารางบันทึกผลการทดสอบลงในไฟล์ answers.md

---

# Lab L2 · answers.md (EN)

Name: 
Student ID: 
Repo link: 

## Q1 · Order of checks
Why must the ifs in `gradeFor()` go from A down? If `if (score >= 50) return 'D';` were the first check, what would `gradeFor(85)` return? And why does 101 throw instead of returning F?


## Q2 · null safety
Why is `nickname` a `String?` but `name` a `String`? What does `nickname ?? name` give for each student in your app?


## Q3 · Layout
When you removed the `Expanded` around the name, what did you see (copy the error text), and why? What value does `LayoutBuilder` use to pick Row or Column, and why is that better than a fixed width?


## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | Nok’s score = 85 (as given) | the circle shows A |  |
| Boundary | change it to 80, press r | A |  |
| Boundary | change it to 79.9, press r | B+ |  |
| Boundary | change it to 49.9, press r | F |  |
| Failure | change it to 101, press r | red screen, RangeError (then set it back to 85) |  |
| Layout | rotate to landscape | 3 cards in one row, the long name wraps, no stripes |  |
| Automated | `flutter test` | “All tests passed!” |  |

## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)
