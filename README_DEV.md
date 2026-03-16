## วิธีรันโปรเจค Go REST API บน Windows

คุณสามารถรันโปรเจคนี้บน Windows ได้ 2 วิธีหลัก ๆ:

### วิธีที่ 1: ใช้ Docker Desktop (แนะนำง่ายที่สุด)
หากคุณติดตั้ง Docker Desktop สำหรับ Windows แล้ว ให้ทำตามขั้นตอนนี้:

1. เปิด **PowerShell** หรือ **Command Prompt** ในโฟลเดอร์โปรเจค
2. สร้างไฟล์ `.env` (ถ้ายังไม่มี) โดยคัดลอกจาก `.env.example`:
   ```powershell
   copy .env.example .env
   ```
3. รันคำสั่ง:
   ```powershell
   docker-compose up -d
   ```
   หรือถ้าต้องการดู logs แบบสด:
   ```powershell
   docker-compose up
   ```
4. เมื่อ container ทำงานแล้ว เข้าใช้งานได้ที่ `http://localhost:8001`
5. หยุดการทำงานด้วย:
   ```powershell
   docker-compose down
   ```

### วิธีที่ 2: รันบนเครื่องโดยตรง (ต้องติดตั้ง Go, PostgreSQL, Redis)

#### ขั้นตอนที่ 1: ติดตั้งสิ่งที่จำเป็น
- **Go** (เวอร์ชัน 1.21+) [ดาวน์โหลด](https://golang.org/dl/)
- **PostgreSQL** [ดาวน์โหลด](https://www.postgresql.org/download/windows/)
- **Redis** (สามารถใช้ Redis for Windows แบบไม่เป็นทางการ หรือใช้ WSL ก็ได้) [Redis on Windows](https://github.com/microsoftarchive/redis/releases)

#### ขั้นตอนที่ 2: ติดตั้งเครื่องมือช่วย (swag)
```powershell
go install github.com/swaggo/swag/cmd/swag@latest
```
ตรวจสอบว่า `%GOPATH%\bin` อยู่ใน `PATH` แล้ว

#### ขั้นตอนที่ 3: ตั้งค่าตัวแปรสภาพแวดล้อม
สร้างไฟล์ `.env` ในโฟลเดอร์โปรเจค หรือตั้งค่า environment variables ใน PowerShell ดังนี้:
```powershell
$env:POSTGRES_HOST="localhost"
$env:POSTGRES_DB="your_db"
$env:POSTGRES_USER="your_user"
$env:POSTGRES_PASSWORD="your_password"
$env:POSTGRES_PORT="5432"
$env:JWT_SECRET="your_secret_key"
$env:API_SECRET_KEY="your_api_key"
# ตัวแปรอื่น ๆ ตามต้องการ
```
หรือถ้าต้องการให้คงอยู่ถาวร ให้เพิ่มใน System Environment Variables

#### ขั้นตอนที่ 4: ดึง dependencies และสร้าง Swagger docs
```powershell
go mod tidy
go mod vendor
swag init -g ./cmd/server/main.go -o ./docs
```

#### ขั้นตอนที่ 5: รันแอปพลิเคชัน
```powershell
go run cmd/server/main.go
```
แอปจะเริ่มที่ `http://localhost:8001`

### หมายเหตุเพิ่มเติม
- หาก你没有 Docker Desktop และไม่ต้องการติดตั้ง PostgreSQL/Redis แยก คุณสามารถใช้ **WSL 2 (Windows Subsystem for Linux)** แล้วรันทุกอย่างภายใน Linux subsystem ได้
- ตรวจสอบให้แน่ใจว่าพอร์ต 8001, 5432 (PostgreSQL), 6379 (Redis) ไม่ถูกใช้งานโดยโปรแกรมอื่น
- ดูเอกสาร API ได้ที่ `http://localhost:8001/swagger/index.html` เมื่อแอปทำงานแล้ว

หากพบปัญหาการเชื่อมต่อฐานข้อมูล ให้ตรวจสอบว่า PostgreSQL และ Redis เริ่มทำงานแล้ว และค่าต่าง ๆ ใน `.env` ถูกต้อง