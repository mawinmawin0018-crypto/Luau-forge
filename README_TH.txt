LUAU FORGE — วิธีติดตั้งและใช้งาน

ข้อกำหนด:
- ต้องโฮสต์ไฟล์ผ่าน HTTPS (เช่น GitHub Pages หรือเว็บโฮสต์ที่รองรับ HTTPS)
- PWA ไม่สามารถติดตั้งจากไฟล์ HTML ที่เปิดใน Files โดยตรงได้
- iPhone/iPad: เปิด URL ด้วย Safari > Share > Add to Home Screen > Add
- เปิดไอคอน Luau Forge จากหน้า Home Screen เพื่อใช้งานแบบ standalone
- หลังเปิดครั้งแรก Service Worker จะ cache ไฟล์หลักเพื่อใช้งานออฟไลน์

การใช้งาน:
1. พิมพ์หรือวางโค้ด Luau ใน Code Editor
2. Check Script ตรวจโครงสร้างพื้นฐานเท่านั้น ไม่ใช่ Luau compiler
3. Save ดาวน์โหลดไฟล์ .luau และเก็บรายการไว้ใน local storage ของเบราว์เซอร์
4. Open เปิดไฟล์ .lua/.luau/.txt จากเครื่อง
5. Copy Code แล้วนำไปวางใน Roblox Studio เพื่อรัน/ทดสอบใน experience ของคุณ

ข้อจำกัดสำคัญ:
เว็บแอปนี้เป็น editor และตัวตรวจรูปแบบเบื้องต้น ไม่ใช่ Roblox executor
iOS ไม่อนุญาตให้เว็บแอปทั่วไปฉีดหรือรันโค้ดภายใน Roblox Client
โค้ด Roblox API เช่น game:GetService() ต้องรันใน Roblox Studio/สภาพแวดล้อม Roblox ที่ถูกต้อง
