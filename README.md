# Resume — นายคชาทัช พฤฒิพงศภัค

เว็บไซต์เรซูเม่ส่วนตัว สร้างด้วย **HTML + CSS + Bootstrap 5** พร้อม Navbar แบบ Responsive
(Desktop แสดงทักษะ 4 คอลัมน์ / Tablet 2 คอลัมน์ / มือถือ 1 คอลัมน์) ใช้ยื่นให้สถานประกอบการดูตอนฝึกงานได้จริง

## โครงสร้างไฟล์
```
resume/
├── index.html          หน้าเว็บหลัก
├── css/
│   └── style.css        สไตล์ทั้งหมด (ธีมสีเขียวเข้ม-ทอง แนว IT)
├── js/
│   └── script.js         เมนู Hamburger, ปีลิขสิทธิ์, เอฟเฟกต์ scroll
├── images/
│   ├── avatar-placeholder.svg   รูปโปรไฟล์ตัวอย่าง (วงกลม) — แทนที่ด้วยรูปจริง
│   └── at-symbol.svg            รูปสัญลักษณ์ @ ใช้กันสแปมในอีเมลสถาบัน
└── README.md
```

## สิ่งที่ควรแก้ไขก่อนส่งจริง ✏️
1. **รูปโปรไฟล์**: เปลี่ยน `images/avatar-placeholder.svg` เป็นรูปถ่ายจริงของคุณ
   (แนะนำไฟล์สี่เหลี่ยมจัตุรัส เช่น `profile.jpg`) แล้วแก้ `src` ใน `index.html` ส่วน `<header id="home">`
2. **ชื่อภาษาอังกฤษ**: ตรวจสอบคำสะกด "Kachathat Phreutthiphongphak" ให้ตรงกับเอกสารราชการ
3. **เกรดเฉลี่ย (GPAX)** และ **ชื่อโรงเรียนมัธยม** ในส่วน Education
4. **อีเมลสถาบัน**: ปัจจุบันตั้งเป็น `kachathat.p@pim.ac.th` (ตัวอย่าง) แก้ให้ตรงกับอีเมลจริงของคุณ
5. **ลิงก์ Facebook/Line**: ปัจจุบันแสดงเป็นข้อความ ถ้าต้องการให้คลิกได้ ใส่ `href="ลิงก์โปรไฟล์จริง"` ในแท็ก `<a>`
6. **ทักษะและเปอร์เซ็นต์** ในส่วน Skills ปรับให้ตรงกับความสามารถจริง
7. **กิจกรรม/ผลงาน** ในส่วน Activities ใส่ผลงานจริงของคุณ

## วิธี Deploy ขึ้น GitHub Pages
1. สร้าง repository ใหม่บน GitHub เช่น `resume`
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (คงโครงสร้างโฟลเดอร์ `css/`, `js/`, `images/` ไว้เหมือนเดิม)
3. ไปที่ **Settings → Pages**
4. เลือก **Branch: main**, โฟลเดอร์ **/ (root)** แล้วกด **Save**
5. รอสักครู่ เว็บไซต์จะพร้อมใช้งานที่
   `https://<ชื่อผู้ใช้ GitHub ของคุณ>.github.io/resume/`
6. นำลิงก์นี้ไปใช้ยื่นตามที่อาจารย์กำหนด

## เทคโนโลยีที่ใช้
- HTML5 (Semantic sections, Anchor link navigation)
- CSS3 (Custom properties, responsive grid, animations)
- Bootstrap 5.3 (Navbar Toggle, Grid system, Progress bar)
- Bootstrap Icons
- Google Fonts: Kanit, Sarabun, JetBrains Mono
- Vanilla JavaScript (เมนูมือถือ, scroll reveal)
