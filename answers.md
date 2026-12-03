# Lab L2 · answers.md (TH)

ชื่อ-สกุล: นายพัฒน์ธนิน ปลอดขาว
รหัสนักศึกษา: 67113514
ลิงก์ repo: https://github.com/Nakarto/lap2_grade

## Q1 · ลำดับเงื่อนไข
ใน `gradeFor()` (lib/grade.dart) แต่ละ `if` คืนค่าทันทีที่เงื่อนไขแรกเป็นจริง และเงื่อนไขเป็นแบบ `score >= ขอบล่าง` เท่านั้น (ไม่มีขอบบน) จึงต้องเช็กจากขอบล่างที่สูงที่สุด (A, 80) ลงมา ถ้าย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก คะแนนทุกค่าที่ ≥ 50 จะติดเงื่อนไขนี้ก่อน ดังนั้น `gradeFor(85)` จะได้ `'D'` แทน `'A'`
คะแนน 101 ต้อง throw `RangeError` เพราะเป็นข้อมูลที่ผิด (อยู่นอกช่วง 0–100) ถ้าคืน `'F'` จะเท่ากับเดาผลและซ่อนบั๊กของข้อมูล (นักศึกษาที่ได้ 101 จะกลายเป็นตก) การ throw ทำให้เห็นปัญหาทันที (จอแดงในแอป หรือ `throwsRangeError` ในเทสต์) แล้วไปแก้ข้อมูลที่ต้นทาง

## Q2 · null safety
ใน `class Student` นักศึกษาทุกคนต้องมีชื่อ `name` จึงเป็น `String` (required, ห้าม null) แต่ชื่อเล่นไม่ใช่ทุกคนจะมี `nickname` จึงเป็น `String?` (เป็น null ได้) คอมไพเลอร์บังคับให้จัดการกรณี null ก่อนใช้ ซึ่ง getter `displayName => nickname ?? name;` ทำหน้าที่นี้: ถ้า `nickname` ไม่เป็น null ใช้ nickname ถ้าเป็น null ใช้ `name`
ในแอปของผม: Nok Srisuk (ไม่มี nickname) → แสดง "Nok Srisuk", Somchai Jaidee (nickname 'Chai') → แสดง "Chai", Supitcha Wongsawat-Rattanaporn Na Ayutthaya (ไม่มี nickname) → แสดงชื่อเต็ม

## Q3 · Layout
ตอนลบ `Expanded` รอบ Column ของชื่อใน `ResultCard` จะเห็นแถบเหลืองดำที่ขอบขวาของการ์ดชื่อยาว และ error:
`A RenderFlex overflowed by 381 pixels on the right.` (วัดในหน้าจอกว้าง 360, ผ่าน `flutter test`)
สาเหตุคือ `Row` ไม่จำกัดความกว้างให้ลูกที่ไม่ flex ทำให้ `Text` วัดความกว้างตามความยาวชื่อทั้งบรรทัดโดยไม่ตัดบรรทัด จึงล้นการ์ด เมื่อใส่ `Expanded` กลับ ลูกได้ความกว้างที่เหลือแบบมีขอบเขต ข้อความจึงขึ้นบรรทัดใหม่ได้
`LayoutBuilder` ใน `GradePage` ใช้ `box.maxWidth` (ความกว้างจริงที่พื้นที่ส่วนนั้นได้รับ) เทียบกับ `breakpoint = 600`: มากกว่า 600 → `Row` ที่การ์ดแต่ละใบอยู่ใน `Expanded`, ไม่เช่นนั้น → `Column` ดีกว่ากำหนดความกว้างตายตัวเพราะตัดสินจากพื้นที่จริง จึงใช้ได้กับทุกขนาดจอ ทั้งแนวตั้ง/แนวนอน มือถือ/แท็บเล็ต/เว็บ และไม่ล้นเมื่อจอแคบกว่าค่าที่กำหนดไว้

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | A |
| Boundary | แก้เป็น 80 แล้วกด r | A | A |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | B+ |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | F |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | เกิด RangeError ตอน build `ResultCard` (`student.grade` → `gradeFor(101)`), แก้กลับเป็น 85 แล้ว |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้น 2 บรรทัด ไม่มีแถบ (ภาพ S2) |
| Automated | `flutter test` | “All tests passed!” | `00:00 +12: All tests passed!` (12 tests) |

หมายเหตุ: แถว Normal/Boundary/Failure ทดสอบโดยใส่คะแนนของ Nok ผ่าน `GradePage(items: …)` ใน widget test ชั่วคราว แล้วอ่านตัวอักษรในวงกลม แทนการแก้ไฟล์และกด r บน emulator ภาพ S1/S2 ถ่ายจากแอปที่รันบนเว็บ (`flutter run -d web-server`) ขนาด 360×780 และ 844×390

## การใช้ AI
ใช้ Claude Code (โมเดล Claude Opus 5.5) ช่วยเขียนโค้ด Step 1–5 ตามสไลด์ รันและอ่านผล `flutter test`, ทดลองลบ `Expanded` เพื่อเก็บข้อความ error, ถ่ายภาพ S1/S2 และร่างคำตอบใน answers.md นี้ ผมตรวจทานและยืนยันผลเอง

---

# Lab L2 · answers.md (EN)

Name: Phatthanin Plodkhao
Student ID: 67113514
Repo link: https://github.com/Nakarto/lap2_grade

## Q1 · Order of checks
Each `if` in `gradeFor()` (lib/grade.dart) returns as soon as the first condition is true, and every condition is only `score >= lower bound` (no upper bound). So the checks must start from the highest lower bound (A, 80) and go down. If `if (score >= 50) return 'D';` were first, every score ≥ 50 would match it, so `gradeFor(85)` would return `'D'` instead of `'A'`.
101 throws a `RangeError` because it is invalid data (outside 0–100). Returning `'F'` would be a guess that hides the data bug (a student with 101 would fail). Throwing makes the problem visible at once (red screen in the app, `throwsRangeError` in the test) so the data is fixed at the source.

## Q2 · null safety
In `class Student`, every student must have a `name`, so it is a non-nullable `String` (required). Not every student has a nickname, so `nickname` is `String?` and may be null. The compiler makes me handle the null case before using it; the getter `displayName => nickname ?? name;` does that: if `nickname` is not null it is used, otherwise `name`.
In my app: Nok Srisuk (no nickname) → "Nok Srisuk", Somchai Jaidee (nickname 'Chai') → "Chai", Supitcha Wongsawat-Rattanaporn Na Ayutthaya (no nickname) → the full name.

## Q3 · Layout
With the `Expanded` around the name Column in `ResultCard` removed, the long-name card shows yellow-black stripes on the right, and the error:
`A RenderFlex overflowed by 381 pixels on the right.` (measured at 360 px wide, in `flutter test`)
A `Row` does not limit the width of non-flex children, so the `Text` measures itself as one line as long as the full name and overflows the card. With `Expanded`, the child gets the remaining width as a bounded constraint, so the text can wrap.
The `LayoutBuilder` in `GradePage` uses `box.maxWidth` (the real width that part of the screen gets) and compares it with `breakpoint = 600`: wider → a `Row` with each card in `Expanded`, otherwise a `Column`. This is better than a fixed width because the choice follows the real space, so it works on any screen size and orientation (phone, tablet, web) and does not overflow when the screen is narrower than a hard-coded value.

## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | Nok’s score = 85 (as given) | the circle shows A | A |
| Boundary | change it to 80, press r | A | A |
| Boundary | change it to 79.9, press r | B+ | B+ |
| Boundary | change it to 49.9, press r | F | F |
| Failure | change it to 101, press r | red screen, RangeError (then set it back to 85) | RangeError while building `ResultCard` (`student.grade` → `gradeFor(101)`); set back to 85 |
| Layout | rotate to landscape | 3 cards in one row, the long name wraps, no stripes | 3 cards in one row, long name on 2 lines, no stripes (S2) |
| Automated | `flutter test` | “All tests passed!” | `00:00 +12: All tests passed!` (12 tests) |

Note: the Normal/Boundary/Failure rows were run by passing Nok’s score through `GradePage(items: …)` in a temporary widget test and reading the letter in the circle, not by editing the file and pressing r on the emulator. S1/S2 were taken from the app running on the web (`flutter run -d web-server`) at 360×780 and 844×390.

## AI use
I used Claude Code (Claude Opus 5.5 model) to write the code for Steps 1–5 from the slides, run and read `flutter test`, remove `Expanded` once to capture the error text, take screenshots S1/S2, and draft these answers. I reviewed and confirmed the results myself.
