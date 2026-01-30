# คู่มือการเข้าใช้งาน Canvas - Adaptability & Learning Agility

เว็บไซต์คู่มือการเข้าใช้งาน Canvas LMS สำหรับคอร์สเรียน Adaptability & Learning Agility ในระบบ SMART CITIZEN

## คุณสมบัติ

### ✨ ดีไซน์และ UI/UX
- **ฟอนต์**: Kodchasan (ฟอนต์ไทยที่อ่านง่าย)
- **สีสัน**: Gradient สีสันสดใส พื้นหลังแบบ Dark Theme
- **Tailwind CSS**: ใช้ Tailwind CSS สำหรับการออกแบบที่ทันสมัย

### 🎨 เอฟเฟกต์และ Animation
- **Hover Lift Effect**: การ์ดลอยขึ้นเมื่อ hover
- **Icon Bounce**: ไอคอนกระดอนเมื่อ hover
- **Gradient Animation**: ข้อความ gradient เคลื่อนไหว
- **Color Transitions**: เปลี่ยนสีเมื่อ hover
- **Click Animation**: เอฟเฟคเมื่อคลิก
- **Fade-in Animation**: แสดงเนื้อหาแบบค่อยๆ ปรากฏเมื่อ scroll
- **Pulse Glow Effect**: เอฟเฟคเรืองแสงสำหรับหัวข้อหลัก
- **Smooth Scrolling**: เลื่อนหน้าจออย่างนุ่มนวล
- **Custom Scrollbar**: Scrollbar ที่สวยงาม

### 📱 Responsive Design
- รองรับทุกขนาดหน้าจอ (มือถือ, แท็บเล็ต, เดสก์ทอป)
- ปรับขนาดฟอนต์และ layout อัตโนมัติ
- Navigation ที่ใช้งานง่ายบนทุกอุปกรณ์

### ♿ Accessibility (การเข้าถึงสำหรับผู้พิการ)
- รองรับ Screen Reader
- ใช้ `aria-label` และ `alt` text ครบถ้วน
- รองรับการนำทางด้วยคีย์บอร์ด (กด Escape เพื่อกลับด้านบน)
- Semantic HTML สำหรับการเข้าถึงที่ดีขึ้น

## โครงสร้างเนื้อหา

เว็บไซต์แบ่งออกเป็น 3 ส่วนหลัก:

### 📝 ส่วนที่ 1: สำหรับผู้ที่ยังไม่มี Account Canvas (หน้า 3-12)
- ขั้นตอนการสมัครสมาชิกใน SMART CITIZEN
- การกรอกข้อมูลส่วนตัว
- การตั้งรหัสผ่าน
- การยืนยันอีเมล
- การลงทะเบียนเรียนคอร์ส

### 🔓 ส่วนที่ 2: สำหรับผู้ที่มี Account Canvas (หน้า 13-19)
- ขั้นตอนการเข้าสู่ระบบ Canvas
- การเข้าถึง Dashboard
- การค้นหาและลงทะเบียนคอร์ส
- การเข้าสู่บทเรียน
- การ Check-in ก่อนเรียน

### 🆘 ส่วนที่ 3: วิธีแก้ปัญหา Login เข้าสู่ระบบไม่ได้ (หน้า 20-24)
- การรีเซ็ตรหัสผ่าน
- ขั้นตอนการเปลี่ยนรหัสผ่านใหม่

## ไฟล์ในโปรเจค

```
adaptability-manual-website/
├── index.html          # ไฟล์ HTML หลัก
├── images/             # โฟลเดอร์รูปภาพ (001.webp - 024.webp)
└── README.md           # ไฟล์นี้
```

## การใช้งาน

1. เปิดไฟล์ `index.html` ในเว็บเบราว์เซอร์
2. ใช้เมนูด้านบนเพื่อนำทางไปยังส่วนต่างๆ
3. คลิกที่รูปภาพหรือการ์ดเพื่อดูรายละเอียด
4. เลื่อนหน้าจอเพื่อดูเอฟเฟกต์ fade-in
5. กด Escape เพื่อกลับไปด้านบนของหน้า

## เทคโนโลยีที่ใช้

- HTML5
- Tailwind CSS (via CDN)
- JavaScript (Intersection Observer API)
- Google Fonts (Kodchasan)

## ข้อมูลเพิ่มเติม

- **ผู้พัฒนา**: Movelab Team
- **องค์กร**: Vulcan Coalition
- **ปี**: 2026
- **คอร์ส**: Adaptability & Learning Agility
- **ลิงก์ลงทะเบียน**: https://canvas.instructure.com/enroll/A4YHPM

---

© 2026 Movelab Team. All rights reserved.
