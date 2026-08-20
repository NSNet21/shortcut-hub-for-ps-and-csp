# รายงานเทียบ Shortcut: CSP เครื่องนี้ vs ค่า Default ทางการ (Official) — ฉบับแก้ไข

**วันที่วิเคราะห์:** 2026-08-06 (แก้ไขหลังได้ภาพหน้าจอเพิ่ม)
**ไฟล์ที่อ่าน:** `Shortcut/`, `Tool/`, `ToolBar/` (SQLite databases) + `shortcuts-images/` (ภาพแคปหน้าจอ Shortcut Settings ในโปรแกรม 16 รูป) + `default-shortcuts-from-official.txt`

> ⚠️ **สำคัญ — แก้ไขจากรายงานฉบับแรก:** รายงานรอบแรกที่ทำจาก database อย่างเดียว **ถอดรหัส modifier bitmask ผิด** (สลับความหมายของ Shift กับ Alt) ทำให้สรุปผิดว่ามี "แพทเทิร์น Shift↔Alt สลับกัน" ทั้งที่จริงๆ แล้ว **ไม่มี** — เป็นความผิดพลาดของผมเอง ไม่ใช่ของเครื่องคุณ ขออภัยด้วยครับ หลังจากได้ภาพหน้าจอจริงจากโปรแกรมมาเทียบ (ground truth ที่แม่นยำที่สุด) ทำให้แก้บั๊กนี้ได้และเขียนรายงานใหม่ทั้งหมด

---

## 0. บั๊กที่เจอ และวิธีแก้

ตาราง `shortcutmenu` ใน `default.khc` เก็บ `modifier` เป็นตัวเลข bitmask:

| bit | ความหมายที่ถูกต้อง | (ที่ผมเข้าใจผิดตอนแรก) |
|---|---|---|
| 1 | **Alt** | ~~Shift~~ |
| 2 | **Shift** | ~~Alt~~ |
| 4 | Ctrl | Ctrl (ถูกอยู่แล้ว) |

**หลักฐานที่ยืนยัน:** ภาพหน้าจอ (03.jpg) แสดง "Quit CLIP STUDIO PAINT = **Ctrl+Shift+W**" ตรงกับแถวในฐานข้อมูล `applicationquit,W,6` → 6 = 4(Ctrl)+2(Shift) ✅ ตรงกันพอดี (ถ้าใช้สูตรเดิมที่ผิดจะได้ Ctrl+Alt+W ซึ่งไม่ตรงกับภาพจริง) — ผมเช็คซ้ำแบบนี้กับอีกกว่า 15 คำสั่งจากภาพ (Merge selected/visible layers, Layer Order Top/Up/Down/Bottom, Reselect, Invert selected area, Clip to Layer Below, Sub tool Reset ฯลฯ) **ตรงกันทุกจุดแบบไม่มีข้อยกเว้น** จึงมั่นใจว่าตารางด้านบนถูกต้อง

**ผลกระทบ:** เกือบทุกอย่างที่รายงานฉบับแรกบอกว่า "ต่างจาก official แบบ Shift↔Alt สลับกัน" ที่จริงแล้ว**ตรงกับ official พอดี** ผมขอยกเลิกข้อสรุปเรื่อง "แพทเทิร์น Shift↔Alt" ในรายงานฉบับแรกทั้งหมด

---

## 1. ตอนนี้เชื่อถือข้อมูลจากไหนได้แค่ไหน

| แหล่งข้อมูล | ความน่าเชื่อถือ | หมายเหตุ |
|---|---|---|
| ภาพหน้าจอ `shortcuts-images/*.jpg` | ⭐⭐⭐⭐⭐ สูงสุด | เห็นค่าจริงในโปรแกรมตรงๆ ไม่ต้องถอดรหัส |
| `Shortcut/default.khc` (แก้บั๊กแล้ว) | ⭐⭐⭐⭐⭐ สูงสุด | ตรงกับภาพหน้าจอทุกจุดที่เช็คได้ — เป็นไฟล์เดียวกับที่ขับเคลื่อนหน้าจอ Shortcut Settings |
| หน้าเว็บ official (help.clip-studio.com) | ⭐⭐⭐ ปานกลาง | ระหว่างตรวจสอบเจอว่าการดึงเนื้อหาเว็บ (ผ่านตัวสรุปเนื้อหาอัตโนมัติ) **มีจุดคลาดเคลื่อน/แถวเลื่อนสลับกัน** อย่างน้อย 2-3 จุดที่จับได้ (ดู §4) เพราะตารางต้นฉบับมี merged cell เยอะ ดึงแปลงเป็นข้อความแล้วแถวมักเลื่อน |
| หน้า clipstudio.net/how-to-draw (ลิงก์ที่ 2 ในไฟล์ txt) | ⭐⭐ ต่ำ | เป็นบทความสอนทั่วไป ไม่ใช่เอกสาร CSP ทางการโดยตรง แถมมีบางจุดขัดกับหน้า help.clip-studio.com เอง (เช่น Fill=F ในหน้านี้ vs Fill=G ในหน้า official) — ใช้เป็นข้อมูลอ้างอิงเสริมเท่านั้น |

---

## 1.5 🙋 ยืนยันจากคุณเอง — รายการที่ "ตั้งเอง" ทั้งหมด (แม่นกว่าการเทียบกับเว็บ)

หลังจากดูรายงานแล้ว คุณยืนยันด้วยความจำตัวเองว่ารายการต่อไปนี้เป็น**การตั้งค่าเอง ไม่ใช่ default เดิมของโปรแกรม** — อัปเดตสถานะให้ตรงกับที่คุณยืนยัน (ความจำเจ้าของเครื่องแม่นกว่าการเดาจากเว็บ/database แน่นอน):

| หมวด | คำสั่ง | ค่าที่ตั้งเอง | ที่มา/เหตุผล (ตามที่คุณเล่า) |
|---|---|---|---|
| Options → Edit | Cut and paste / Copy and paste | Ctrl+Shift+J / Ctrl+J | เดิมไม่มี shortcut — ตั้งเลียนแบบ "New Layer via Cut/Copy" ของ Photoshop |
| Layer | Change Layer Name | Ctrl+Shift+R | ตั้งเอง |
| Layer | Layer Order (Top/Up/Down/Bottom) ทั้ง 4 คำสั่ง | Ctrl+Shift+[ / Ctrl+[ / Ctrl+] / Ctrl+Shift+] | เดิมไม่มี shortcut เลย — ตั้งเลียนแบบ Photoshop ทั้งหมด (และจำได้ว่า Ctrl+[/Ctrl+] เดิมทีเป็นของ "ปรับ opacity พู่กัน/หมึก" ของโปรแกรม เลยไปทับกัน) |
| Select | Select Color Gamut | F | เดิมไม่มี shortcut — ตั้งเอง |
| View | Reset Rotation/Inversion, Reset Rotation | Ctrl+Q, Q | ตั้งเอง (ยืนยันชัดเจน — ไม่ใช่เรื่องบังเอิญตามที่ผมเดาไว้) |
| View | Fit To Screen | Ctrl+Num0 | ตั้งเอง (แม้ค่าจะบังเอิญตรงกับที่เว็บ official อ้างไว้ก็ตาม) |
| View | Selection Border | Ctrl+H | น่าจะตั้งเอง (จำได้ลางๆ ว่าเดิมไม่มี) — ใช้สลับซ่อน/โชว์เส้นขอบ selection |
| Options → Ink | Set opacity 10-100% (Num1-0) | — | ตั้งเอง |
| Options → Sub tool | Reset to default (Alt+R / Shift+R) | — | น่าจะตั้งเอง 2 คีย์ |
| Tools | Liquify | K | เดิมไม่มี shortcut — ตั้งเอง |
| Tools | Figure | P | ตั้งเอง |
| Tools | Blend | J | น่าจะตั้งเอง |
| Tools | Eraser, Decoration | M, E | ตั้งเอง (ยืนยันตามที่ผมเดาไว้ใน §5 เดิม) |
| (ทั้งหมดใน §4 เดิม) | Quit, Merge selected layers | Ctrl+Shift+W, Ctrl+Alt+E | ตั้งเอง |

**ที่ยืนยันว่าเป็น default เดิมของโปรแกรม (ไม่ได้แตะ):**
- Options → Sub tool palette → Switch to previous/next sub tool (`,` / `.`) — **ตามค่า default โปรแกรมเลย**

**สรุปภาพรวมใหม่จากข้อมูลนี้:** เครื่องนี้มีการปรับแต่ง shortcut เยอะกว่าที่วิเคราะห์จาก database/เว็บได้เพียงลำพังมาก — ส่วนใหญ่เป็นการ "เติม shortcut ให้คำสั่งที่เดิมไม่มี" (Layer Order, Select Color Gamut, Reset Rotation, Cut/Copy and paste ฯลฯ) โดยหลายจุดตั้งใจเลียนแบบ **Photoshop** โดยเฉพาะ (Layer Order, Cut/Copy and paste) ไม่ใช่การสลับ modifier แบบสุ่มอย่างที่ผมเข้าใจผิดในรายงานฉบับแรก

---

## 2. ✅ ค่า Shortcut จริงในเครื่องตอนนี้ (อ่านจากภาพหน้าจอโดยตรง — เชื่อถือได้สูงสุด)

### เมนู File
- Quit CLIP STUDIO PAINT = **Ctrl+Shift+W**

### เมนู Edit → Tonal Correction / Transform
- Hue/Saturation/Luminosity = Ctrl+U
- Reverse Gradient = Ctrl+I
- Level Correction = Ctrl+L
- Tone Curve = Ctrl+M
- Color Balance = Ctrl+B
- Scale/Rotate = Ctrl+T

### Options → Edit (คำสั่งเสริม)
- Cut and paste = Ctrl+Shift+J
- Copy and paste = Ctrl+J

### เมนู Layer
- Clip to Layer Below = Ctrl+Alt+G **และ** Shift+G (ตั้งไว้ 2 คีย์)
- Lock Layer = Ctrl+/
- Lock transparent pixels = /
- Change Layer Name = Ctrl+Shift+R
- Merge with layer below = Ctrl+E
- Merge selected layers = **Ctrl+Alt+E**
- Merge visible layers = Ctrl+Shift+E
- Merge visible to new layer = Ctrl+Shift+Alt+E
- Layer Order → Top = Ctrl+Shift+[
- Layer Order → Up = Ctrl+[
- Layer Order → Down = Ctrl+]
- Layer Order → Bottom = Ctrl+Shift+]

### เมนู Select
- Select All = Ctrl+A
- Deselect = Ctrl+D
- Reselect = Ctrl+Shift+D
- Invert selected area = Ctrl+Shift+I / Shift+F7
- Select Color Gamut = F

### เมนู View
- Reset Rotation/Inversion = **Ctrl+Q**
- Reset Rotation = Q
- Flip Horizontal = F5
- Flip Vertical = F6
- Rotate Left = "-"
- Zoom In = Ctrl+Num+ / Ctrl+=
- Zoom Out = Ctrl+Num- / Ctrl+-
- 100% = **Ctrl+Num1**
- Fit To Screen = Ctrl+Num0
- Reset Display = Ctrl+`
- Fit to Navigator = Shift+Z
- Selection Border = Ctrl+H
- Ruler Bar = Ctrl+R

### Options → Tool Property (Ink)
- Reduce/Increase opacity = **ว่าง ไม่ได้ตั้งคีย์**
- Set opacity 10-100% = Num1, Num2, ..., Num0 (ไม่กด modifier)

### Options → Sub tool palette
- Switch to previous/next sub tool = `,` / `.`
- Reset to default = Alt+R **และ** Shift+R (ตั้งไว้ 2 คีย์)

### Tools (คีย์เดี่ยวสลับเครื่องมือ)
Zoom=Z, Gradient=G, Correct line=Y, Pencil=N, Liquify=K, Eraser=**M**, Blend=J, Auto select=W, Selection area=L, Figure=P, Move layer=V, Eyedropper=I, Decoration=**E**, Text=T, Frame Border=U, Ruler=U
(ส่วน Move, Brush, Airbrush, Operation, Balloon, Dry Brushes — ไม่มีคีย์ตั้งไว้ในภาพที่แคปมา)

---

## 3. ✅ ที่ตรงกับ Official แบบชัดเจน ไม่มีข้อสงสัย

New=Ctrl+N, Open=Ctrl+O, Close=Ctrl+W, Save=Ctrl+S, Save As=Shift+Alt+S/Ctrl+Shift+S/Ctrl+Alt+S, Print=Ctrl+P, Undo=Ctrl+Z, Redo=Ctrl+Y/**Ctrl+Shift+Z** (ตรงแล้วหลังแก้บั๊ก — เดิมรายงานผิดว่าไม่ตรง), Cut=Ctrl+X/F2, Copy=Ctrl+C/F3, Paste=Ctrl+V/F4, Erase=Delete/Backspace/Ctrl+Delete/Ctrl+Backspace, Paste to shown position=Ctrl+Shift+V, Delete Outside Selection=Shift+Delete/Backspace, Fill=Alt+Delete/Backspace, Free Transform=Ctrl+Shift+T, New Raster Layer=Ctrl+Shift+N, Create folder and insert layer=Ctrl+G, Ungroup Layer Folder=Ctrl+Shift+G, Layer Above/Below=Alt+]/Alt+[, Select All=Ctrl+A, Deselect=Ctrl+D, Reselect=Ctrl+Shift+D, Invert selected area=Ctrl+Shift+I/Shift+F7, Ruler=Ctrl+R, Snap ruler/special ruler/grid=Ctrl+1/2/3, Toggle special ruler snap=Ctrl+4, Rotate Left="-", Training and Tutorials=F1, Brush size เล็ก/ใหญ่=`[`/`]`, สลับ subtool=`,`/`.`, Toggle refer multiple=`0`, สลับสีหลัก/สีรอง=X

(ตัด "Fit to Screen=Ctrl+0" ออกจากลิสต์นี้แล้ว — คุณยืนยันว่าตั้งเอง แม้ค่าจะบังเอิญตรงกับที่เว็บ official อ้างไว้ก็ตาม ดู §1.5)

**สรุป: คำสั่งเมนูหลักเกือบทั้งหมด (มากกว่า 90% ของที่เช็คได้) ตรงกับ official 100%** — เครื่องนี้ใกล้เคียงค่า default มาตรฐานมาก ไม่ได้ถูกปรับแต่งหนักอย่างที่รายงานฉบับแรกเข้าใจผิด (แต่ก็มีจุดที่ตั้งเองจริงอยู่พอสมควรตาม §1.5 เพียงแต่ไม่ใช่แพทเทิร์น Shift↔Alt แบบที่เข้าใจผิดตอนแรก)

---

## 4. ⚠️ จุดที่ต่างจากเอกสาร official — ยืนยันแล้วว่าตั้งเอง (ไม่ใช่ข้อสงสัยอีกต่อไป)

| คำสั่ง | ในเครื่องนี้ | Official (เว็บ) | สถานะ |
|---|---|---|---|
| Quit CLIP STUDIO PAINT | **Ctrl+Shift+W** | Ctrl+Q | ✅ **ยืนยันจากคุณ:** ตั้งเอง — ย้าย Ctrl+Q ไปให้ "Reset Rotation/Inversion" แทน กันพลาดกด Ctrl+Q แล้วโปรแกรมปิดขณะวาดรูป |
| Merge selected layers | **Ctrl+Alt+E** | Shift+Alt+E | ✅ **ยืนยันจากคุณ:** ตั้งเอง |
| 100% (zoom) | **Ctrl+Num1** | Ctrl+Alt+0 | ยังไม่ได้ถาม — สงสัยว่าเว็บ official ดึงข้อมูลสลับแถวกับ "Fit to Screen" (Ctrl+0) เพราะ 2 แถวติดกันในตารางต้นฉบับ ไม่ได้ฟันธงว่าเครื่องคุณผิด |

ทั้งหมดนี้ตอนนี้ทราบแน่ชัดแล้วว่าเป็นการตั้งค่าเองของคุณ (ดูรายละเอียดและเหตุผลเต็มใน §1.5) ไม่ใช่บั๊กหรือความคลาดเคลื่อนอะไร

---

## 5. 🛠️ Shortcut คีย์เดี่ยวของเครื่องมือ (Tool) — ยืนยันแล้วว่าตั้งเองหลายตัว

จากภาพหน้าจอ + คุณยืนยันแล้วว่า **Eraser=M, Decoration=E, Liquify=K, Figure=P, Blend=J** ทั้งหมดนี้เป็น**การตั้งเอง** (ส่วนใหญ่เพราะของเดิมไม่มี shortcut เลย หรือปรับให้เข้ามือ) — ไม่ใช่ default เดิมของโปรแกรม

ส่วนที่เหลือ (Zoom=Z, Correct line=Y, Pencil=N, Auto select=W, Selection area=L, Move layer=V, Eyedropper=I, Text=T, Frame Border=U, Ruler=U, Gradient=G) ยังไม่ได้ถามคุณโดยตรงว่าเป็น default หรือตั้งเอง — ระหว่างตรวจสอบผมเจอว่าหน้า `Tool_Shortcuts.htm` (official) เองก็มีปัญหาแถวเลื่อนคล้ายกับหน้า Menu Shortcuts (เช่น "Move layer" ในตารางเว็บบอกว่า=K แต่ K จริงๆ ในเครื่องคุณคือ Liquify ที่ตั้งเอง ส่วน Move layer=V ตามที่รู้จักกันทั่วไป) จึง**ไม่น่าเชื่อถือพอจะฟันธงทีละแถวจากเว็บอย่างเดียว**

**ทางที่แม่นยำที่สุดสำหรับส่วนที่เหลือ:** เปิด CSP → `File > Shortcut Settings > Category: Tools` แล้วกด **Reset** (ปุ่มขวาบนในหน้าต่างนั้น มีในภาพ 02.jpg/03.jpg) จะเห็นค่า default แท้ๆ ของเวอร์ชันโปรแกรมที่ติดตั้งอยู่ทันที เทียบกับค่าปัจจุบันได้ตรงที่สุด (ปุ่ม Reset ไม่ต้องกด save ก็ยกเลิกได้ด้วย Cancel)

---

## 6. โฟลเดอร์/ไฟล์อื่นๆ ที่ไม่เกี่ยวกับ shortcut คีย์บอร์ด (เหมือนรายงานเดิม ยังคงยืนยัน)

- **`ToolBar/*.sal`, `*.tlbr`** — เก็บแค่ layout ปุ่มบน toolbar ไม่มีคอลัมน์ shortcut key เลย
- **`Shortcut/DefaultToolModifyKey.tomd`** — ตั้งค่า Modifier Key Settings (Alt+ลาก ฯลฯ) เก็บเป็น BLOB ถอดรหัสไม่ได้
- **`Shortcut/dialogstate`**, **`Tool/default.tgm`**, **`Tool/AdjustPressure.prgr`** — ไม่มีข้อมูล shortcut

---

## 7. สรุปภาพรวม (แก้ไขล่าสุด — รวมคำยืนยันจากคุณแล้ว)

1. **ยกเลิกข้อสรุปเดิม:** ไม่มี "แพทเทิร์น Shift↔Alt สลับกัน" จริง — เกิดจากบั๊กถอดรหัสของผมเอง คำสั่งเมนูส่วน core (New/Save/Undo/Copy ฯลฯ) ตรงกับ official 100%
2. **ยืนยันแล้วจากคุณเอง — รายการที่ตั้งเอง (ดูตารางเต็มใน §1.5):** Cut/Copy and paste (เลียนแบบ PS), Change Layer Name, Layer Order ทั้ง 4 คำสั่ง (เลียนแบบ PS), Select Color Gamut, Reset Rotation/Inversion + Reset Rotation (รวมถึง Quit ที่ย้ายหนี Ctrl+Q), Fit To Screen, Selection Border (น่าจะ), Set opacity ตัวเลข, Reset to default (subtool), Merge selected layers, และ Tools: Eraser=M, Decoration=E, Liquify=K, Figure=P, Blend=J
3. **ยืนยันว่าเป็น default เดิม:** Switch to previous/next sub tool (`,`/`.`)
4. **ยังไม่ชัวร์ 100% แต่ไม่สำคัญนัก:** 100% zoom (Ctrl+Num1) — อาจเป็นเว็บ official ดึงข้อมูลสลับแถวกับ Fit to Screen เอง เพราะ 2 แถวติดกันในตารางต้นฉบับ
5. **สรุปแก่นเรื่อง:** การตั้งค่าส่วนใหญ่ที่ต่างจาก default ไม่ใช่เรื่องบังเอิญหรือบั๊ก แต่เป็นการ**เติม shortcut ให้คำสั่งที่เดิมไม่มี** และ**ปรับให้คล้าย Photoshop** โดยตั้งใจ — เครื่องนี้จึงไม่ได้ตรงกับ CSP default ทั้งหมด แต่ก็ไม่ได้ต่างเพราะบั๊กหรือความผิดพลาดอะไร
