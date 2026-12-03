# Lab L2 · answers.md (TH)

ชื่อ-สกุล: นายพัฒน์ธนิน ปลอดขาว
รหัสนักศึกษา: 67113514
ลิงก์ repo: https://github.com/Nakarto/lap2_grade

## Q1 · ลำดับเงื่อนไข
ใน `gradeFor()` แต่ละ if จะ return ออกไปเลยตั้งแต่ตัวแรกที่เป็นจริง แล้วทุกตัวเช็กแค่ `score >= ...` ไม่ได้เช็กขอบบน เลยต้องไล่จาก A (80) ลงมา ไม่งั้นคะแนนสูง ๆ จะไปติดเกรดต่ำก่อน
ถ้าเอา `if (score >= 50) return 'D';` ขึ้นไปไว้บรรทัดแรก `gradeFor(85)` จะได้ D เพราะ 85 ก็มากกว่า 50 เลยหลุดออกตรงนั้นเลย
ส่วน 101 ที่ต้อง throw ก็เพราะคะแนนเกิน 100 มันเป็นไปไม่ได้ แปลว่าข้อมูลผิดมาตั้งแต่ต้น ถ้าคืน F ไปเฉย ๆ คนที่ได้ 101 จะกลายเป็นตก แล้วเราก็ไม่รู้ด้วยว่าข้อมูลมีปัญหา พอ throw `RangeError` แอปจะขึ้นจอแดงให้เห็นทันที (ในเทสต์ก็เช็กด้วย `throwsRangeError`) จะได้ไปแก้ข้อมูลให้ถูก

## Q2 · null safety
ทุกคนต้องมีชื่อ `name` เลยเป็น `String` ธรรมดา ห้ามเป็น null แต่ชื่อเล่นบางคนก็ไม่มี `nickname` เลยต้องเป็น `String?` ซึ่ง Dart จะไม่ยอมให้เอาไปใช้ตรง ๆ จนกว่าจะจัดการกรณี null ก่อน
ผมใช้ `displayName => nickname ?? name;` คือถ้ามีชื่อเล่นก็โชว์ชื่อเล่น ถ้าไม่มี (null) ก็โชว์ชื่อจริงแทน
ในแอป: Nok Srisuk ไม่มีชื่อเล่น เลยขึ้น "Nok Srisuk" / Somchai Jaidee มีชื่อเล่น Chai เลยขึ้น "Chai" / Supitcha Wongsawat-Rattanaporn Na Ayutthaya ไม่มีชื่อเล่น เลยขึ้นชื่อเต็ม

## Q3 · Layout
ตอนลองเอา `Expanded` ที่ครอบชื่อใน `ResultCard` ออก การ์ดของคนชื่อยาวขึ้นแถบเหลืองดำตรงขอบขวา แล้วมี error ว่า
`A RenderFlex overflowed by 381 pixels on the right.` (ลองที่จอกว้าง 360)
เพราะ Row ไม่ได้บอกลูกว่ามีที่กว้างได้แค่ไหน Text ก็เลยวางชื่อยาวเป็นบรรทัดเดียวจนล้นการ์ด พอใส่ Expanded กลับ ชื่อได้ความกว้างที่เหลือแบบมีขอบเขต เลยตัดขึ้นบรรทัดใหม่ได้
ส่วน `LayoutBuilder` ใน `GradePage` จะดู `box.maxWidth` คือความกว้างจริงที่ได้ ถ้าเกิน `breakpoint` (600) ก็เรียงการ์ดเป็น Row ถ้าไม่เกินก็เป็น Column ดีกว่าการกำหนดความกว้างตายตัวเพราะมันดูจากพื้นที่จริงตอนนั้น จะหมุนจอ ใช้แท็บเล็ต หรือเปิดบนเว็บ ก็ปรับให้เองและไม่ล้น

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | A |
| Boundary | แก้เป็น 80 แล้วกด r | A | A |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | B+ |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | F |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | เกิด RangeError ตอน build การ์ดของ Nok (`gradeFor(101)`) แก้กลับเป็น 85 แล้ว |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | การ์ด 3 ใบอยู่แถวเดียว ชื่อยาวตัดเป็น 2 บรรทัด ไม่มีแถบ (ภาพ S2) |
| Automated | `flutter test` | “All tests passed!” | `00:00 +12: All tests passed!` (12 tests) |

หมายเหตุ: แถว Normal/Boundary/Failure ทดสอบโดยส่งคะแนนของ Nok เข้า `GradePage(items: …)` ใน widget test ชั่วคราว แล้วดูตัวอักษรในวงกลม ไม่ได้แก้ไฟล์แล้วกด r บน emulator ส่วนภาพ S1/S2 ถ่ายจากแอปที่รันบนเว็บ (`flutter run -d web-server`) ขนาด 360×780 และ 844×390

## การใช้ AI
ใช้ Claude Code (Claude Opus 5.5) ช่วยเขียนโค้ด Step 1–5 ตามสไลด์ รัน `flutter test` ลองเอา Expanded ออกเพื่อดู error ถ่ายภาพ S1/S2 และช่วยร่างคำตอบในไฟล์นี้ ผมอ่านทวนและเช็กผลเองก่อนส่ง

---

# Lab L2 · answers.md (EN)

Name: Phatthanin Plotkhao
Student ID: 67113514
Repo link: https://github.com/Nakarto/lap2_grade

## Q1 · Order of checks
In `gradeFor()` each if returns as soon as one is true, and they only check `score >= ...` with no upper limit. So they have to go from A (80) down, otherwise a high score would hit a lower grade first.
If `if (score >= 50) return 'D';` was the first line, `gradeFor(85)` would give D, because 85 is also >= 50 so it returns right there.
101 throws because a score over 100 can't happen, so the data is wrong. If it just returned F, that student would fail and nobody would notice the bad data. Throwing a `RangeError` shows a red screen right away (and the test checks it with `throwsRangeError`), so I know to fix the data.

## Q2 · null safety
Everyone has a `name`, so it's a normal `String` that can't be null. Not everyone has a nickname, so `nickname` is `String?`, and Dart won't let me use it directly until I handle the null case.
I used `displayName => nickname ?? name;`, so if there's a nickname it shows the nickname, if it's null it shows the real name.
In my app: Nok Srisuk has no nickname, so it shows "Nok Srisuk" / Somchai Jaidee has the nickname Chai, so it shows "Chai" / Supitcha Wongsawat-Rattanaporn Na Ayutthaya has no nickname, so it shows the full name.

## Q3 · Layout
When I took out the `Expanded` around the name in `ResultCard`, the long-name card got yellow-black stripes on the right and this error:
`A RenderFlex overflowed by 381 pixels on the right.` (tested at 360 wide)
A Row doesn't tell its child how wide it can be, so the Text puts the long name on one line and it runs out of the card. With Expanded back, the name gets the leftover width as a limit, so it can wrap.
The `LayoutBuilder` in `GradePage` looks at `box.maxWidth`, the real width it gets. If it's more than `breakpoint` (600) the cards go in a Row, otherwise a Column. That's better than a fixed width because it uses the space it actually has, so rotating, a tablet, or the web all just work without overflow.

## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | Nok’s score = 85 (as given) | the circle shows A | A |
| Boundary | change it to 80, press r | A | A |
| Boundary | change it to 79.9, press r | B+ | B+ |
| Boundary | change it to 49.9, press r | F | F |
| Failure | change it to 101, press r | red screen, RangeError (then set it back to 85) | RangeError while building Nok's card (`gradeFor(101)`); set back to 85 |
| Layout | rotate to landscape | 3 cards in one row, the long name wraps, no stripes | 3 cards in one row, long name on 2 lines, no stripes (S2) |
| Automated | `flutter test` | “All tests passed!” | `00:00 +12: All tests passed!` (12 tests) |

Note: the Normal/Boundary/Failure rows were run by passing Nok’s score into `GradePage(items: …)` in a temporary widget test and reading the letter in the circle, not by editing the file and pressing r on the emulator. S1/S2 were taken from the app running on the web (`flutter run -d web-server`) at 360×780 and 844×390.

## AI use
I used Claude Code (Claude Opus 5.5) to help write the code for Steps 1–5 from the slides, run `flutter test`, take Expanded out to see the error, take screenshots S1/S2, and help draft the answers in this file. I read through it and checked the results myself before handing in.
