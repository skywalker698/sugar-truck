# ค้นหารถบรรทุก อก. (PWA) — v1

หน้าแอปสำหรับติดตั้งลงมือถือ/คอมพิวเตอร์ ครอบเว็บ Google Apps Script เดิมไว้ใน iframe

## ขึ้น GitHub Pages
1. สร้าง repository ใหม่ แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (ไว้ที่ root)
2. Settings → Pages → Source: Deploy from a branch → เลือก `main` / `/ (root)` → Save
3. เปิด `https://<ชื่อผู้ใช้>.github.io/<ชื่อ repo>/`

## เปลี่ยนลิงก์ Apps Script
แก้ที่ `src` ของ `<iframe id="frame">` ใน `index.html`

## ฟีเจอร์
- ติดตั้งเป็นแอปได้ทั้ง Android / iOS / คอมพิวเตอร์ (มีหน้าสอนติดตั้งบน iOS)
- ปุ่ม **เต็มจอ** ซ่อนแถบบน เพิ่มพื้นที่ดูผลค้นหา (จำค่าไว้ แตะปุ่มวงกลมมุมขวาบนเพื่อเปิดแถบกลับ)
- ปุ่มรีเฟรชดึงข้อมูลล่าสุด, โหลดใหม่อัตโนมัติเมื่อกลับมาออนไลน์
- Service Worker รอเครือข่ายสูงสุด 4 วินาทีแล้วใช้แคช (เหมาะกับสัญญาณอ่อน)
- ตรวจเบราว์เซอร์ในแอป (LINE/Facebook/IG): LINE เด้งไปเบราว์เซอร์ภายนอกอัตโนมัติ, แอปอื่นแสดงวิธีเปิดด้วย Safari/Chrome
- แจ้งอัปเดตเวอร์ชันใหม่ด้วยแถบ "กดอัปเดต"

## หมายเหตุฝั่ง Apps Script
- Deploy เป็น Web app: Execute as: Me / Who has access: Anyone
- `doGet` ต้องมี `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` และ `.addMetaTag('viewport', 'width=device-width, initial-scale=1')` ไม่เช่นนั้นจะไม่แสดงใน iframe
- ช่องค้นหาในหน้า Apps Script ควรใช้ฟอนต์ ≥ 16px เพื่อไม่ให้ iOS ซูมอัตโนมัติ

## ข้อจำกัดของ iOS
- ต้องกด แชร์ → เพิ่มไปยังหน้าจอโฮม เอง (แอปมีหน้าสอนให้)
- แอปที่เพิ่มลงหน้าจอโฮมมี storage แยกจาก Safari

## อัปเดตเวอร์ชัน
เมื่อแก้ไฟล์ในแอป ให้เปลี่ยนเลขเวอร์ชัน `V` ใน `sw.js` (ตอนนี้ truck-search-v1) — ผู้ใช้จะเห็นแถบ "มีเวอร์ชันใหม่ กดอัปเดต"

## ไอคอน
สร้างด้วย `tools/mkicon.py` (Python + Pillow) — รถบรรทุกบรรทุกอ้อย + แว่นขยาย บนพื้นเขียว รวมไอคอน maskable สำหรับ Android
