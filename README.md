# 🧩 Sneat Laravel + Vue 3 Admin Starter (Docker + Sail + MariaDB)

โครงสร้างโปรเจกต์นี้ใช้ **Laravel 12** ทำงานร่วมกับ **Vue 3 (Vite)**  
พัฒนาและรันในสภาพแวดล้อม Docker ด้วย **Laravel Sail**

---

## 🚀 โครงสร้างหลัก

| Path | Description |
|------|--------------|
| `app/` | Laravel backend (controllers, models, services) |
| `resources/js/` | Vue 3 + Vite frontend (Sneat theme) |
| `routes/` | Laravel routes |
| `docker-compose.yml` | คอนฟิกสำหรับ Sail |
| `.env` | ตัวแปรสภาพแวดล้อม เช่น DB, URL |
| `package.json` | Dependency ของ frontend |
| `vite.config.js` | คอนฟิก Vite |
| `composer.json` | Dependency ของ Laravel |

---

## ⚙️ สเปคสภาพแวดล้อม

- PHP 8.4 (ผ่าน Laravel Sail)
- Laravel Framework 12.x
- Node 20.x + npm 10.x
- Vue 3 + Vite 5
- MariaDB 11.4
- Redis
- Meilisearch
- Mailpit (ทดสอบอีเมลในเครื่อง)

---

## 🐳 เริ่มต้นใช้งาน

### 1️⃣ ติดตั้ง Dependencies
```bash
composer install
cp .env.example .env
php artisan key:generate
```

### 2️⃣ ติดตั้ง Laravel Sail (ถ้ายังไม่มี)
```bash
composer require laravel/sail --dev
php artisan sail:install --with=mysql,redis,meilisearch
```

> ⚠️ หมายเหตุ: โปรเจกต์นี้ได้ปรับ service `mysql` ให้ใช้ **MariaDB 11.4** แล้ว  
> ไม่ต้องแก้ชื่อ service — `.env` ใช้ `DB_HOST=mysql` ได้เลย

---

## 🧱 ตั้งค่า Docker / Sail

### 3️⃣ เปิดคอนเทนเนอร์
```bash
./vendor/bin/sail up -d
```

### 4️⃣ ตรวจสอบ service ทั้งหมด
```bash
./vendor/bin/sail ps
```

ควรเห็นสถานะขึ้น “Up” เช่น:
```
sneat_app-laravel.test-1  Up (healthy)  0.0.0.0:8081->80/tcp
sneat_app-mysql-1         Up (healthy)  0.0.0.0:3306->3306/tcp
sneat_app-redis-1         Up (healthy)
sneat_app-mailpit-1       Up (healthy)  0.0.0.0:8026->8025/tcp
```

---

## 🧩 ตั้งค่าฐานข้อมูล (.env)
```env
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=sail
DB_PASSWORD=password
```

### 5️⃣ สร้างตาราง
```bash
./vendor/bin/sail artisan migrate
```

---

## 🖥️ รัน Frontend (Vite Dev Server)

```bash
./vendor/bin/sail npm install --legacy-peer-deps
./vendor/bin/sail npm run dev
```

เปิดเบราว์เซอร์ไปที่:

- 🌐 Frontend: [http://localhost:5173](http://localhost:5173)
- ⚙️ Laravel backend (Sail): [http://localhost:8081](http://localhost:8081)

---

## 🧠 คำสั่งใช้งานที่พบบ่อย

| คำสั่ง | ความหมาย |
|---------|-----------|
| `./vendor/bin/sail up -d` | เปิดคอนเทนเนอร์ทั้งหมด |
| `./vendor/bin/sail down -v` | ปิดและลบ volume ทั้งหมด |
| `./vendor/bin/sail artisan migrate:fresh --seed` | รีเซ็ตฐานข้อมูลและ seed ข้อมูลใหม่ |
| `./vendor/bin/sail bash` | เข้าภายในคอนเทนเนอร์หลัก |
| `./vendor/bin/sail npm run build` | build ไฟล์ production |
| `./vendor/bin/sail artisan test` | รันทดสอบ |

---

## 🧹 แก้ไขปัญหาที่พบบ่อย

| ปัญหา | วิธีแก้ |
|--------|----------|
| Port 80 / 1025 ถูกใช้งาน | ปิด service ที่ใช้พอร์ตนั้น หรือแก้พอร์ตใน `docker-compose.yml` |
| npm error `video.js 7.x` | ใช้คำสั่ง `npm install --legacy-peer-deps` |
| vite: not found | ลบ `node_modules` แล้ว `npm install` ใหม่ใน Sail |
| MariaDB เตือน `Access denied for user` | ตรวจสอบ `.env` ให้ตรงกับ `DB_USERNAME` / `DB_PASSWORD` |

---

## 🧭 โครงสร้างเบื้องต้น (สำหรับผู้พัฒนา)

```bash
sneat_app/
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
│   ├── js/            # Vue 3 + Sneat
│   ├── views/         # Laravel Blade
│   └── styles/
├── routes/
├── storage/
├── docker-compose.yml
├── vite.config.js
├── package.json
└── README.md
```

---

## 📦 เป้าหมายถัดไป

1. นำโครงสร้าง backend จาก `voice_evaluation_tool` มารวมกับ Sneat  
2. ปรับ route และ component Vue ให้รองรับระบบประเมินเสียง  
3. ตั้งค่า Docker ให้ build production อัตโนมัติ (CI/CD)

---

> 🛠 Maintained by: `@jonsnow`  
> 📅 Updated: October 2025  
> ⚡️ Framework: Laravel 12 + Vue 3 + Vite 5 + MariaDB 11.4
