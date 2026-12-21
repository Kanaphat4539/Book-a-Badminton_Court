# Book-a-Badminton_Court
ระบบจองคอร์ดแบดมินตันภายในองค์กร

---

## 📌 การวิเคราะห์การใช้งาน 3rd Party (Third Party) ในระบบ

**3rd Party (บุคคลภายนอก หรือ ผู้ให้บริการภายนอก)** ในบริบทของระบบเว็บไซต์ คือ บุคคล องค์กร หรือผู้ให้บริการภายนอกที่ไม่ได้เป็นเจ้าของเว็บไซต์โดยตรง แต่เข้ามามีส่วนร่วมในการให้บริการ API, เครื่องมือ หรือโครงสร้างพื้นฐานเสริมบนเว็บไซต์

---

### 1. แผนภาพสถาปัตยกรรมและการเชื่อมต่อ 3rd Party (Architecture & 3rd Party Diagram)

```mermaid
flowchart TB
    subgraph Users ["ผู้ใช้งาน (Users)"]
        Browser["เว็บเบราว์เซอร์ / ผู้ใช้งาน"]
    end

    subgraph Internal_System ["ระบบภายในเว็บไซต์ (Self-Hosted / Internal System)"]
        direction TB
        subgraph Frontend_App ["Frontend (Next.js 16 + React 19)"]
            FE_UI["หน้าบ้าน (Dashboard / Booking / News)"]
            QR_Scanner["ตัวอ่าน/สร้าง QR Code (Local Library)"]
            Auth_State["จัดการ Token / Session (Local)"]
        end

        subgraph Backend_API ["Backend (NestJS 11)"]
            Auth_Module["ระบบ Auth & JWT (Bcrypt + Passport)"]
            Court_Module["ระบบจัดการคอร์ด (Courts Service)"]
            Booking_Module["ระบบจองและเช็คอิน (Bookings Service)"]
            Cron_Module["ระบบตั้งเวลารายวัน (NestJS Cron Scheduler)"]
        end

        subgraph Database ["ฐานข้อมูล (Self-Hosted DB)"]
            DB[("MySQL Container / SQLite<br/>TypeORM")]
        end
    end

    subgraph Third_Party_Services ["3rd-Party Services & CDNs (บริการภายนอกที่เว็บนี้ดึงมาใช้)"]
        Google_Fonts["Google Fonts & Material Symbols<br/>(CDN ฟอนต์และไอคอน)"]
        Image_CDNs["Image Providers / CDNs<br/>(Unsplash, Wikimedia, Dynamic Design)"]
        SMTP["SMTP Server<br/>(ลิงก์ตั้งรหัสผ่านใหม่ เมื่อกำหนดค่า)"]
    end

    subgraph Not_Used_3rd_Party ["3rd-Party ที่ไม่มีการเชื่อมต่อในเว็บนี้ (Not Used)"]
        No_OAuth["❌ ไม่มี Third-Party OAuth<br/>(Google Sign-in, LINE Login, Auth0)"]
        No_Payment["❌ ไม่มี Payment Gateway<br/>(Stripe, Omise, 2C2P)"]
        No_SMS["❌ ไม่มี SMS Provider<br/>(Twilio, LINE Notify)"]
        No_Cloud_DB["❌ ไม่มี Cloud BaaS<br/>(Firebase, Supabase)"]
    end

    %% Interactions
    Browser -->|"เปิดหน้าเว็บ"| FE_UI
    FE_UI -->|"เรียกใช้ฟอนต์และไอคอน"| Google_Fonts
    FE_UI -->|"โหลดรูปภาพแบนเนอร์/ภาพประกอบ"| Image_CDNs
    FE_UI -->|"ยิง API Request (Axios)"| Backend_API
    Backend_API -->|"อ่านและเขียนข้อมูล"| DB
    Backend_API -->|"ส่งลิงก์รีเซ็ตรหัสผ่าน"| SMTP
```

---

### 2. รายการ 3rd Party ที่ "มี" การใช้งานในระบบ (Used 3rd-Party)

| ประเภท 3rd Party | ผู้ให้บริการ / เครื่องมือ | รายละเอียดและหน้าที่การทำงาน |
| :--- | :--- | :--- |
| **1. Font & Icon CDN Services** | **Google Fonts & Material Symbols** | ดึงฟอนต์ `Inter` และไอคอน `Material Symbols Outlined` ผ่าน CDN (`fonts.googleapis.com`) สำหรับตกแต่งหน้าตา UI |
| **2. External Image / Media CDNs** | **Unsplash / Wikimedia / Dynamic Design** | ดึงภาพประกอบพื้นหลังและโลโก้จากภายนอกมาแสดงผลบนหน้าเว็บไซต์ เช่น ภาพคอร์ดแบดมินตัน และภาพนักกีฬา |
| **3. Open-Source Libraries (Client-side / In-App Engine)** | **`html5-qrcode` & `react-qr-code`** | ไลบรารีภายนอกสำหรับเปิดกล้องอุปกรณ์เพื่อสแกน QR Code และสร้าง QR Code หน้าคอร์ด (ประมวลผลภายในเครื่องผู้ใช้) |
| | **`framer-motion` & `tsparticles`** | ไลบรารีสำหรับสร้าง Animation และลูกเล่น Particle บนหน้า UI |
| **4. Email (เมื่อกำหนดค่า)** | **SMTP Server** | ส่งลิงก์ตั้งรหัสผ่านใหม่ไปยังอีเมลนักศึกษา ผ่าน `nodemailer` |

---

### 3. รายการ 3rd Party ที่ "ไม่มี" การใช้งานในระบบ (Not Used)

1. **ไม่มี Payment Gateway ภายนอก** (เช่น Stripe, Omise, GB Prime Pay, 2C2P)
   - *เหตุผล:* ระบบออกแบบมาสำหรับการจองคอร์ดภายในองค์กร จึงไม่มีการเชื่อมต่อระบบตัดเงินหรือ API ธนาคารภายนอก
2. **ไม่มี Third-Party Authentication / OAuth** (เช่น Google Login, Facebook Login, LINE Login, Firebase Auth, Auth0)
   - *เหตุผล:* ระบบพัฒนาการยืนยันตัวตนแบบ Self-Hosted JWT Token ร่วมกับการเข้ารหัสรหัสผ่านด้วย `bcrypt` ภายในเซิร์ฟเวอร์ NestJS เอง
3. **ไม่มี SMS Gateway ภายนอก** (เช่น Twilio, LINE Notify)
   - *เหตุผล:* การกู้รหัสผ่านใช้ลิงก์ทางอีเมลที่ส่งผ่าน SMTP เท่านั้น
4. **ไม่มี Cloud Database / BaaS ภายนอก** (เช่น Firebase Firestore, Supabase, MongoDB Atlas)
   - *เหตุผล:* ข้อมูลทั้งหมดถูกจัดเก็บในฐานข้อมูล MySQL ที่รันผ่าน Docker หรือ SQLite ที่โฮสต์อยู่ภายในเครื่องเซิร์ฟเวอร์เอง

---

## 📌 วิธีการรันระบบเพื่อทดสอบในเครื่อง (Local Development)

### ตั้งค่าระบบลืมรหัสผ่าน

ระบบกู้รหัสผ่านรองรับบัญชีนักศึกษาที่มีอีเมล `@kmitl.ac.th` เท่านั้น บัญชี Admin ยังไม่มีอีเมลในข้อมูลบัญชี จึงต้องให้ผู้ดูแลระบบตั้งรหัสผ่าน Admin ผ่านกระบวนการจัดการระบบโดยตรง

ตั้งค่า `FRONTEND_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` และ `SMTP_FROM` ให้กับ backend ตามตัวอย่างใน `backend/.env.example` โดย `FRONTEND_URL` ต้องเป็น origin ของเว็บที่ผู้ใช้เปิดได้จริง (เช่น `http://localhost:3000` เมื่อรันแยก หรือ `http://localhost:3001` เมื่อรันผ่าน Docker Compose) โปรดใช้ HTTPS สำหรับเว็บที่เปิดใช้งานจริง หากไม่ตั้งค่า SMTP API จะแจ้งว่าไม่พร้อมใช้งาน และจะไม่มีการส่งอีเมล

เมื่อขอรีเซ็ต ระบบส่งลิงก์ไปยังอีเมลที่ลงทะเบียนไว้ ลิงก์มีอายุ 15 นาที ใช้ได้ครั้งเดียว จำกัดการขอซ้ำแต่ละบัญชีอย่างน้อย 60 วินาที และจำกัดคำขอจากแต่ละ IP ที่ 30 ครั้งต่อ 10 นาทีต่อ backend instance หลังตั้งรหัสใหม่ session เดิมของบัญชีนักศึกษาจะหมดสิทธิ์ใช้ API หากวาง backend หลัง reverse proxy ที่เชื่อถือได้และปิดการเข้าถึง backend โดยตรง ให้ตั้ง `TRUST_PROXY_HOPS` ตามจำนวน proxy hops เพื่อให้ระบบเห็น IP ผู้ใช้จริง และจำกัดคำขอที่ proxy เพิ่มสำหรับระบบที่เปิดใช้งานสาธารณะ

สามารถเลือกรันระบบได้ 2 วิธี คือผ่าน Docker Compose (แนะนำ) หรือรันแยกส่วนด้วยตนเอง

### วิธีที่ 1: รันผ่าน Docker Compose (ง่ายและแนะนำ)
เหมาะสำหรับการรันระบบทั้งหมดขึ้นมาพร้อมกันโดยไม่ต้องตั้งค่าฐานข้อมูลแยก

**สิ่งที่ต้องมี:** ติดตั้ง [Docker Desktop](https://www.docker.com/products/docker-desktop/) ในเครื่อง

1. เปิด Terminal (หรือ Command Prompt / PowerShell)
2. เข้าไปที่โฟลเดอร์หลักของโปรเจกต์ (`C:\Nestjs demo\Badmintor court` หรือโฟลเดอร์ที่เก็บไฟล์ `docker-compose.yml`)
3. รันคำสั่งต่อไปนี้เพื่อสร้างและรัน Container ทั้งหมด:
   ```bash
   docker-compose up -d --build
   ```
4. รอจนกว่าระบบจะรันเสร็จ (จะมีการดาวน์โหลด image และ build หน้าเว็บ)
5. **การเข้าใช้งาน:**
   - **Frontend (หน้าเว็บผู้ใช้):** เข้าถึงได้ที่ `http://localhost:3001`
   - **Backend API:** รันอยู่ที่ `http://localhost:4001`
   - **MySQL Database:** พอร์ต `3306`

*(หากต้องการหยุดการทำงาน ให้ใช้คำสั่ง `docker-compose down`)*

---

### วิธีที่ 2: รันแยกส่วนทีละโปรเจกต์ (Manual Setup)
เหมาะสำหรับนักพัฒนาที่ต้องการแก้ไขโค้ดและดูผลลัพธ์แบบ Real-time (Hot Reload)

**สิ่งที่ต้องมี:** ติดตั้ง [Node.js](https://nodejs.org/) (แนะนำเวอร์ชัน 18 ขึ้นไป) และฐานข้อมูล MySQL (หรือใช้ Docker รันเฉพาะ MySQL)

#### 1. การรันฐานข้อมูล MySQL
สามารถรัน MySQL แยกผ่าน Docker โดยใช้คำสั่ง:
```bash
docker-compose up -d mysql
```
*(การตั้งค่า Database จะอยู่ในไฟล์ `docker-compose.yml` ได้แก่ Database: `badminton_db`, User: `badminton_user`, Password: `password`)*

#### 2. การรัน Backend (NestJS)
เปิด Terminal ใหม่แล้วรันคำสั่ง:
```bash
cd backend
npm install
npm run start:dev
```
*(Backend จะทำงานที่พอร์ต 4000)*

#### 3. การรัน Frontend (Next.js)
เปิด Terminal ใหม่อีกหน้าต่างแล้วรันคำสั่ง:
```bash
cd frontend
npm install
npm run dev
```
*(Frontend จะทำงานที่พอร์ต 3000)*

**การเข้าใช้งานสำหรับวิธีนี้:**
- **Frontend:** `http://localhost:3000`
- **Backend:** `http://localhost:4000`

---

## 📌 การทำงานของเว็บไซต์ (System Workflow)

ระบบนี้ถูกออกแบบมาเพื่อเป็นแอปพลิเคชันสำหรับการจองคอร์ดแบดมินตัน โดยแบ่งการทำงานออกเป็น 3 ส่วนหลัก ดังนี้:

### 1. Frontend (Next.js 16 + React 19)
- **หน้าที่:** เป็นส่วนติดต่อผู้ใช้ (UI) ที่ให้ผู้ใช้งานคลิกดูข้อมูลคอร์ด เลือกวันเวลา และทำการจองคอร์ด
- **การทำงาน:** 
  - เมื่อผู้ใช้เข้ามาที่เว็บไซต์ หน้าเว็บจะทำการดึงข้อมูล (Fetch API) จาก Backend ผ่านทางไลบรารีอย่าง Axios
  - มีหน้าจอสำหรับการล็อกอิน (Login) และจัดการเซสชันของผู้ใช้ (เก็บ Token ไว้ในระบบของเบราว์เซอร์)
  - มีเครื่องมือสำหรับสแกนและสร้าง QR Code (`html5-qrcode`, `react-qr-code`) สำหรับใช้ในการเช็คอินเข้าคอร์ด

### 2. Backend API (NestJS 11)
- **หน้าที่:** เป็นมันสมองของระบบที่คอยรับคำสั่งจาก Frontend ตรวจสอบความถูกต้อง และจัดการข้อมูลในฐานข้อมูล
- **การทำงานหลักๆ:**
  - **Auth Module:** จัดการการล็อกอิน ยืนยันตัวตน และออก JWT Token เพื่อให้แน่ใจว่าผู้ใช้งานมีสิทธิ์เข้าถึงข้อมูล
  - **Courts & Booking Module:** จัดการข้อมูลคอร์ดว่าง การจองคอร์ดใหม่ และการตรวจสอบว่าคอร์ดทับซ้อนกันหรือไม่
  - **Cron / Scheduler Module:** ระบบจะมีการตั้งเวลาตรวจสอบอัตโนมัติ (เช่น ทุกๆ นาทีหรือชั่วโมง) เพื่อยกเลิกการจองที่หมดเวลาเช็คอิน หรือรีเซ็ตคอร์ดที่ใช้งานเสร็จแล้ว

### 3. Database (MySQL)
- **หน้าที่:** เป็นที่เก็บข้อมูลทั้งหมดของระบบอย่างถาวร เช่น ข้อมูลผู้ใช้ ข้อมูลคอร์ด และประวัติการจอง
- **การทำงาน:** Backend จะใช้ TypeORM ในการแปลคำสั่ง TypeScript ให้เป็น SQL เพื่อดึงข้อมูลหรือบันทึกข้อมูลลงฐานข้อมูล

### 🔄 ภาพรวมการไหลของข้อมูล (Basic Data Flow)
1. **User** เข้าสู่ระบบผ่านเบราว์เซอร์ (Frontend)
2. **Frontend** ส่ง Username/Password ไปที่ **Backend**
3. **Backend** ตรวจสอบกับ **Database** และส่ง JWT Token กลับมาให้ Frontend
4. **User** เลือกเวลาและกดจองคอร์ด
5. **Frontend** ส่งข้อมูลการจอง (พร้อม Token) ไปที่ **Backend**
6. **Backend** ตรวจสอบว่าคอร์ดว่างหรือไม่ หากว่างจะบันทึกข้อมูลลง **Database** และส่งสถานะ "สำเร็จ" กลับไป
7. **Frontend** อัปเดตหน้าจอแสดงผลว่า "จองคอร์ดสำเร็จแล้ว"

## Contributors

<table>
  <tr>
    <td align="center" width="145"><a href="https://github.com/Kanaphat4539"><img src="https://github.com/Kanaphat4539.png?size=128" width="64" height="64" alt="" /><br />@Kanaphat4539</a></td>
    <td align="center" width="145"><a href="https://github.com/MIDTION"><img src="https://github.com/MIDTION.png?size=128" width="64" height="64" alt="" /><br />@MIDTION</a></td>
    <td align="center" width="145"><a href="https://github.com/Newtee0bit"><img src="https://github.com/Newtee0bit.png?size=128" width="64" height="64" alt="" /><br />@Newtee0bit</a></td>
  </tr>
</table>
