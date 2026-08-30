# OSISS Money — iPhone 15 Edition

เปิด `index.html` ด้วย Safari ได้ ตัวแอปเก็บรายการไว้ในเครื่องด้วย localStorage และเรียก Gemini REST โดยตรงเมื่อผู้ใช้ตั้ง API Key ใน Settings

## วิธีใช้บน iPhone 15
1. แตก ZIP ในแอป Files
2. เปิด `index.html`
3. ถ้า Safari อนุญาต ให้เปิดหน้าเว็บ
4. กด ⚙️ → วาง Gemini API Key → บันทึก
5. ไป `📷 สแกนสลิป`
6. ถ่ายรูป/เลือกรูปสลิป
7. รอ Gemini อ่าน
8. ตรวจยอด/วันที่/ร้าน/หมวด
9. กด ยืนยันและบันทึก

## เพิ่มเป็นไอคอนหน้า Home
ถ้าเปิดจาก URL ที่โฮสต์บน HTTPS: Safari → Share → Add to Home Screen

## ความปลอดภัย
API Key ถูกเก็บในเครื่องของ iPhone ใน localStorage และไม่ได้ฝังไว้ในไฟล์แจกจ่าย แต่การเรียก Gemini โดยตรงจาก client หมายความว่า Key อยู่ใน client; เหมาะกับการใช้งานส่วนตัว ไม่เหมาะกับการแจกให้หลายคนใช้ร่วมกัน
