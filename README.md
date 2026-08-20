# Shortcut Hub — Photoshop + Clip Studio Paint

ศูนย์รวม shortcut ส่วนตัว สำหรับ Photoshop และ Clip Studio Paint เน้น shortcut ระดับ professional/ลับเฉพาะ ควบคู่กับระดับพื้นฐาน-กลาง เพื่อดู context

## วิธีเปิด

ดับเบิลคลิก `index.html` เปิดด้วยเบราว์เซอร์ได้เลย ไม่ต้องติดตั้งอะไร ไม่ต้องมีเน็ต (ทำงานแบบ offline 100%)

- `Ctrl+K` หรือ `Ctrl+Shift+P` — เปิด command palette ค้นหา shortcut แบบเร็ว
- คลิกหมวดหมู่ฝั่งซ้ายเพื่อกรองทีละกลุ่ม
- แถบตัวกรองด้านบน: เลือกแอป (Photoshop/CSP/ทั้งคู่), ระดับ (มือใหม่/กลาง/มืออาชีพ/ลับเฉพาะ), หรือติ๊ก "เฉพาะ Custom ของฉัน"

## วิธีเพิ่ม shortcut ใหม่

1. เปิด `index.html` ด้วย text editor (แนะนำ VS Code)
2. หา comment `SECTION: DATA` แล้วดูใน array ชื่อ `SHORTCUTS`
3. copy object 1 อันในนั้นมาแก้ไข field:

```js
{
  id: 'unique-id-ห้ามซ้ำ',
  app: 'both',        // 'ps' | 'csp' | 'both' (ใช้ 'both' เฉพาะเมื่อคีย์เหมือนกันเป๊ะทั้งสองโปรแกรม)
  category: 'layer',  // ต้องตรงกับ key ใน MENU_TREE (file/edit/transform/layer/select/view/filter/window/brush/color)
  action: 'ชื่อคำสั่งภาษาไทย',
  winKey: 'Ctrl+Alt+G',
  macKey: 'Cmd+Option+G',
  tier: 'pro',         // 'beginner' | 'intermediate' | 'pro' | 'secret'
  isCustom: false,     // true ถ้าเป็นคีย์ที่ตั้งเอง ไม่ใช่ default โปรแกรม
  overrides: null,     // ถ้า isCustom:true ใส่ id ของ default ที่มันแทนที่ (จะแสดงต่อกันเป็นบล็อกเดียว)
  note: 'คำอธิบายเสริม (ไม่บังคับ)',
  tags: ['keyword', 'เสริมสำหรับค้นหา'] // ไม่บังคับ
}
```

4. บันทึกไฟล์ **เป็น UTF-8 เท่านั้น** (สำคัญมาก — ถ้า editor save เป็น ANSI/TIS-620 ภาษาไทยจะเพี้ยนทันที) แล้วรีเฟรชหน้าเว็บ

หากอยากเพิ่มหมวดหมู่ใหม่ ให้แก้ที่ array `MENU_TREE` ในไฟล์เดียวกัน (อยู่เหนือ `SHORTCUTS`)

## ข้อควรระวัง

- ห้ามแยก data เป็นไฟล์ `.json` แล้ว `fetch()` โหลด — เบราว์เซอร์จะบล็อกด้วย CORS ทันทีเมื่อเปิดไฟล์แบบ double-click (`file://`) ต้อง embed เป็น JS object ในไฟล์เดียวเท่านั้น
- shortcut บางรายการที่ไม่มี default key จากโรงงาน (เช่น Flip Canvas, Transform Selection) มีคำแนะนำให้ตั้งเองไว้ในช่อง note — ให้ผู้ใช้ bind key ที่ตัวเองสะดวกในแต่ละโปรแกรม
