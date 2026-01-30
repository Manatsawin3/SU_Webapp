# SU Webapp — ระบบจองโรงแรม

เว็บแอปพลิเคชันจองโรงแรมและท่องเที่ยว สร้างด้วย **Node.js**, **Express**, **MongoDB** และ **EJS**

---

## การทำงานของระบบ

### สถาปัตยกรรมโดยรวม

- **Backend:** Express.js (Node.js)
- **ฐานข้อมูล:** MongoDB (ผ่าน Mongoose)
- **Frontend:** EJS (เทมเพลต), HTML, CSS
- **พอร์ต:** `http://localhost:3000`

### โฟลว์การทำงานหลัก

1. **server.js** — เริ่มเซิร์ฟเวอร์ Express, เชื่อม MongoDB (`mongodb://localhost:27017/TravelReser`), โหลด static files จาก `public/`, ตั้ง view engine เป็น EJS และ mount routers ต่างๆ
2. **Routes** — รับ request จาก client แล้วดึง/บันทึกข้อมูลผ่าน **Modules (Mongoose)** แล้วส่งผลกลับเป็น HTML (render EJS) หรือ JSON (API)
3. **Views** — ใช้ EJS รวมกับ components เช่น `navbar.ejs`, `footer.ejs` เพื่อแสดงหน้าเว็บ

### ฟีเจอร์และเส้นทาง (Routes)

| ฟีเจอร์ | เส้นทาง | การทำงาน |
|--------|---------|----------|
| หน้าแรก | `GET /home` | แสดงโรงแรม Hot Deals (จาก MongoDB, limit 4) |
| ค้นหา | `GET /search` | หน้าค้นหาโรงแรม |
| ลงทะเบียน | `GET/POST /register` | สมัครสมาชิก (email, password) |
| เข้าสู่ระบบ | `GET/POST /login` | ตรวจสอบ email/password กับ collection User |
| ติดต่อเรา | `GET/POST /contact` | แสดงฟอร์มและบันทึกข้อความลง Contact |
| โปรโมชัน/คูปอง | `GET /promotion`, `POST /addcoupons` | แสดงคูปองและเพิ่มคูปอง (ส่วนลด, รหัส, จำนวนคืน) |
| เพิ่มโรงแรม | `POST /addhotel` | บันทึกข้อมูลโรงแรม (รูป, ชื่อ, ราคา, ที่อยู่, รายละเอียด, rating) |
| หน้ารีวิวโรงแรม | `GET /review/:hotelName` | แสดงโรงแรมและรายการรีวิวของโรงแรมนั้น |
| จอง/ดูโรงแรม | `GET /books/:hotelName` | แสดงรายละเอียดโรงแรมและรีวิวสำหรับจอง |
| เขียนรีวิว | `GET/POST /comment/:hotelName` | ฟอร์มเขียนรีวิวและบันทึกรีวิว (ต้องส่ง email เช่น จาก header) แล้วอัปเดตค่า rating เฉลี่ยของโรงแรม |
| API คอมเมนต์ | `POST /addcomment`, `GET /comments` | เพิ่มความคิดเห็นและดึงรายการคอมเมนต์ (เรียงตามวันที่) |

### โมเดลข้อมูล (MongoDB)

- **Hotel** — โรงแรม (imageLink, name, price, address, details, rating, rooms[])
- **User** — สมาชิก (email, password)
- **Comment** — รีวิว/ความคิดเห็น (email, rating, review, date, hotelId)
- **Contact** — ข้อความติดต่อ (firstname, lastname, email, phone, message)
- **Coupon** — คูปอง (discount, code, nights)

### โครงสร้างโฟลเดอร์สำคัญ

```
├── server.js          # จุดเข้า แก้ไข port และการเชื่อม DB
├── modules/           # Mongoose models (Hotel, User, Comment, Contact, Coupon)
├── routes/            # กำหนด path และ logic ของแต่ละฟีเจอร์
├── views/             # ไฟล์ EJS และ components (navbar, footer)
└── public/CSS/        # สไตล์ของแต่ละหน้า
```

---

## สิ่งที่ได้เรียนรู้

1. **การสร้าง Web Server ด้วย Express** — การใช้ `app.use`, `router.get/post`, แยก route ตามไฟล์ และการส่งคำตอบด้วย `res.render()` และ `res.json()`
2. **การเชื่อม MongoDB กับ Mongoose** — การออกแบบ Schema, สร้าง model, ใช้ `find`, `findOne`, `save` และการอ้างอิงระหว่าง collection (เช่น Comment → Hotel)
3. **การแสดงผลด้วย EJS** — การส่งตัวแปรจาก route ไป view, loop (`forEach`), เงื่อนไข และการแยกส่วนด้วย `include` (navbar, footer)
4. **การรับข้อมูลจาก Client** — การใช้ `express.json()`, `express.urlencoded()` สำหรับ JSON และ form, การอ่าน `req.body`, `req.params`, `req.headers`
5. **การออกแบบ REST-like API** — เส้นทางสำหรับอ่านข้อมูล (GET) และสร้างข้อมูล (POST) แยกตามหน้าที่
6. **การเชื่อม Frontend–Backend** — หน้า EJS ใช้ข้อมูลจาก backend, form ส่งมาที่ route ที่กำหนด, บางจุดใช้ header (เช่น ส่ง email สำหรับรีวิว)
7. **การคำนวณข้อมูลจากฐานข้อมูล** — เช่น ค่า rating เฉลี่ยของโรงแรมจากรายการรีวิวแล้วอัปเดตกลับที่เอกสาร Hotel

---

## สิ่งที่พัฒนาต่อ

1. **ความปลอดภัย**
   - เข้ารหัสรหัสผ่าน (เช่น bcrypt) ไม่เก็บ password แบบ plain text
   - ใช้ session หรือ JWT สำหรับการล็อกอินและตรวจสอบสิทธิ์ก่อนเข้าหน้าจอง/รีวิว
   - ตรวจสอบและกรอง input (validation/sanitize) เพื่อลดความเสี่ยง injection และ XSS

2. **ระบบจองจริง**
   - เพิ่มโมเดลการจอง (วันที่เช็คอิน/เช็คเอาท์, จำนวนห้อง, สถานะ)
   - แสดงประวัติการจองและยกเลิกการจอง
   - ผูกการจองกับ User และ Hotel

3. **การค้นหาและกรอง**
   - ค้นหาโรงแรมตามชื่อ, สถานที่, ราคา, rating
   - กรองตามช่วงราคา จำนวนดาว และวันที่

4. **การชำระเงิน**
   - รองรับช่องทางชำระเงิน (ตามนโยบายของโปรเจกต์)
   - อัปเดตสถานะการจองหลังชำระเงินสำเร็จ

5. **การอัปโหลดรูป**
   - อัปโหลดรูปโรงแรมแทนการเก็บแค่ link
   - ใช้ storage (เช่น local หรือ cloud) และเก็บ path ใน Hotel

6. **การแจ้งเตือนและอีเมล**
   - ส่งอีเมลยืนยันการลงทะเบียนหรือการจอง
   - แจ้งเตือนเมื่อมีโปรโมชันหรือคูปองที่เกี่ยวข้อง

7. **การจัดการคูปอง**
   - ตรวจสอบรหัสคูปองตอนจองและคำนวณส่วนลด
   - กำหนดวันหมดอายุและจำนวนการใช้งาน

8. **การปรับปรุง UX/UI**
   - ปรับให้รองรับมือถือ (responsive)
   - แสดงข้อความสำเร็จ/ผิดพลาดที่ชัดเจนและจัดการ loading state
   - ปรับปรุงหน้า search ให้ใช้ผลจาก API จริง

9. **การทดสอบและ Deploy**
   - เขียน unit/integration test สำหรับ route และ model
   - ตั้งค่า environment (เช่น `.env`) สำหรับ DB URL และ port
   - เตรียม deploy บน hosting หรือ container (เช่น Heroku, Railway, Docker)

---

## วิธีรันโปรเจกต์

1. ติดตั้ง Node.js และ MongoDB ให้พร้อมใช้งาน
2. Clone โปรเจกต์แล้วเปิดที่โฟลเดอร์โปรเจกต์
3. ติดตั้ง dependencies:
   ```bash
   npm install
   ```
4. เปิด MongoDB (ให้รันที่ `localhost:27017` หรือแก้ connection string ใน `server.js`)
5. รันเซิร์ฟเวอร์:
   ```bash
   node server.js
   ```
   หรือใช้ nodemon เพื่อ auto-reload:
   ```bash
   npx nodemon server.js
   ```
6. เปิดเบราว์เซอร์ที่ `http://localhost:3000/home`

---

*โปรเจกต์นี้เป็นส่วนหนึ่งของการเรียนรู้การพัฒนาเว็บแอปพลิเคชันด้วย Node.js และ MongoDB*
