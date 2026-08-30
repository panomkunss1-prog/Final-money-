# OSISS Money — iPhone 15 Web Final v2

## สำคัญ: ใช้ Vercel Drop ได้เลย ไม่ต้องใช้ GitHub
Vercel ระบุว่ารองรับการ Deploy โดยลาก/เลือกไฟล์ ZIP ผ่าน Vercel Drop ได้โดยตรง

1. เปิด https://vercel.com/drop
2. เลือกไฟล์ ZIP นี้
3. Deploy
4. เมื่อได้ URL แล้ว เข้า Project Settings → Environment Variables
5. เพิ่ม:
   - `GEMINI_API_KEY` = API Key ของคุณ
   - `GEMINI_MODEL` = `gemini-2.5-flash`
6. Redeploy
7. เปิด URL บน Safari iPhone 15
8. กด Share → Add to Home Screen

ห้ามใส่ API Key ใน index.html หรือ GitHub
