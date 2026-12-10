# คลังข้อมูลเกษตรและสหกรณ์ สำหรับกรมพัฒนาที่ดิน

เว็บแบบ static สำหรับแสดง ค้นหา และกรองข้อมูลจากเอกสารสรุปสถิติการเกษตรและสหกรณ์ (สผง. ณ ต.ค. 68) จำนวน 9 หน้า
มีตารางรายจังหวัดและรายภาค แดชบอร์ดกราฟ (Chart.js) และภาพหน้าเอกสารต้นฉบับสำหรับอ้างอิง

## โครงสร้างไฟล์

```
index.html            หน้าเว็บหลัก (HTML/CSS/JS ในไฟล์เดียว)
data.json             ข้อมูลทั้งหมดที่หน้าเว็บโหลด
pages/p1–p9.jpg       ภาพหน้าเอกสารต้นฉบับ
pages/t1–t9.jpg       ภาพย่อ
data/provinces.csv    ข้อมูล 77 จังหวัด (ใช้ต่อใน Excel/GIS)
data/budget_moac.csv  งบประมาณหน่วยงาน กษ. ปี 2567–2569
data/source_text.md   ข้อความที่ถอดจากเอกสารครบ 9 หน้า
vercel.json           ตั้งค่า cache สำหรับ Vercel
```

## ทดสอบบนเครื่อง

หน้าเว็บโหลด `data.json` ด้วย fetch จึงต้องเปิดผ่านเว็บเซิร์ฟเวอร์ ไม่ใช่ดับเบิลคลิกไฟล์

```bash
python3 -m http.server 8000
# เปิด http://localhost:8000
```

## นำขึ้น GitHub

```bash
git init
git add .
git commit -m "MOAC-LDD agricultural data dashboard"
git branch -M main
git remote add origin https://github.com/<ชื่อบัญชี>/moac-ldd-dashboard.git
git push -u origin main
```

## Deploy บน Vercel

วิธีที่ 1: ผ่านเว็บ — ไปที่ vercel.com/new → Import repository นี้ → Framework Preset เลือก **Other** →
ไม่ต้องใส่ Build Command, Output Directory เว้นว่าง (ใช้ root) → Deploy

วิธีที่ 2: ผ่าน CLI

```bash
npm i -g vercel
vercel        # ครั้งแรก ตอบคำถามตั้งค่าโปรเจกต์
vercel --prod
```

## การปรับปรุงข้อมูล

แก้ค่าใน `data.json` แล้ว commit/push ใหม่ Vercel จะ deploy ให้อัตโนมัติ
ชื่อจังหวัดใน `data.json` และ `data/provinces.csv` ใช้ชุดเดียวกัน สามารถใช้เป็นคีย์เชื่อมกับข้อมูลชุดดินหรือแผนที่การใช้ที่ดินของ พด.

## หมายเหตุข้อมูล

- ตัวชี้วัดที่ติดป้าย “คำนวณ” เป็นค่าประกอบการวางแผน ไม่ใช่ตัวเลขทางการ
- ร้อยละพื้นที่เกษตรในต้นฉบับคลาดเคลื่อน 4 จังหวัด (น่าน แพร่ ชัยนาท ลพบุรี) หน้าเว็บใช้ค่าคำนวณใหม่ (`agPct`) และเก็บค่าต้นฉบับไว้ใน `agPctSrc`
- แถวแปลงใหญ่ของสระแก้วในต้นฉบับซ้ำกับสมุทรสาคร ควรตรวจกับ co-farm.doae.go.th
- ไลบรารีกราฟโหลดจาก cdnjs (Chart.js 4.4.1)
