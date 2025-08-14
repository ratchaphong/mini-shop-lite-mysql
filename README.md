# mini_shop_lite (MySQL + Prisma)

โครงสร้างฐานข้อมูลร้านค้าขนาดเล็ก พร้อมสคริปต์สำหรับตั้งค่าเครื่อง, สร้างโปรเจกต์, build และ run ด้วย Docker Compose + Prisma และ (ตัวเลือก) NestJS API พร้อม Swagger

## 🗺️ ภาพรวม (Overview)

ระบบนี้ประกอบด้วย:

- **ฐานข้อมูล MySQL 8** + **Adminer** สำหรับจัดการ DB ผ่านเบราว์เซอร์
- **สคีมา Prisma** (Enum/Models/Index/Relation ครบ) สำหรับ generate ORM และจัดการ migration
- **(ตัวเลือก)** **NestJS API** พร้อม **Swagger** เป็นเอกสารอัตโนมัติที่ `/api`

---

**ERD / DBML**: [https://dbdiagram.io/d/mini_shop_lite_dbml-689d404f1d75ee360a82d1bf](https://dbdiagram.io/d/mini_shop_lite_dbml-689d404f1d75ee360a82d1bf)  
**ฐานข้อมูล**: MySQL 8  
**ORM**: Prisma  
**GUI DB**: [Adminer](http://localhost:8080)  
**API Docs (Swagger)**: [http://localhost:3000/api](http://localhost:3000/api) _(เมื่อรัน NestJS API)_
