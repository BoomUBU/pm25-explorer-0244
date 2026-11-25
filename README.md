# PM2.5 Explorer

ระบบสำรวจคุณภาพอากาศ PM2.5 ของประเทศไทย (รายวิชา 1145100 Data Science Toolbox)

## โครงสร้างโครงการ
- `src/` — สคริปต์สำหรับดึงและจัดการข้อมูล (`src/fetch_air4thai.py`)
- `notebooks/` — Jupyter Notebook สำหรับสำรวจข้อมูล (EDA)
- `app/` — แดชบอร์ด Streamlit

## แหล่งข้อมูล
- **แหล่งข้อมูลหลัก:** ระบบรายงานคุณภาพอากาศประเทศไทย **Air4Thai** กรมควบคุมมลพิษ กระทรวงทรัพยากรธรรมชาติและสิ่งแวดล้อม
  - เว็บไซต์: http://air4thai.pcd.go.th
  - API Endpoint ค่าคุณภาพอากาศล่าสุดรายชั่วโมง: `http://air4thai.pcd.go.th/services/getNewAQI_JSON.php`
- **ผลการตรวจ `robots.txt`:**
  - ตรวจสอบ `http://air4thai.pcd.go.th/robots.txt` ด้วย `urllib.robotparser.RobotFileParser` พบว่า `rp.can_fetch("pm25-explorer/0.1 (student project)", "http://air4thai.pcd.go.th/services/getNewAQI_JSON.php")` คืนค่าเป็น **`True`** (อนุญาตให้เข้าถึงและดึงข้อมูลจาก endpoint ดังกล่าวได้)
- **เงื่อนไขการใช้งานและการอ้างอิงแหล่งที่มา:**
  - ข้อมูลคุณภาพอากาศเผยแพร่ต่อสาธารณะโดยกรมควบคุมมลพิษ เพื่อการติดตามเฝ้าระวังและศึกษาวิจัย
  - การนำข้อมูลไปใช้หรือเผยแพร่ต้องอ้างอิงแหล่งที่มาว่า *"ข้อมูลคุณภาพอากาศจากระบบ Air4Thai กรมควบคุมมลพิษ (http://air4thai.pcd.go.th)"*
  - ดึงข้อมูลอย่างสุภาพ (Polite Scraping) โดยระบุ `User-Agent` ของโครงการ กำหนด `timeout` และดึงข้อมูลตามความถี่การอัปเดตจริงของระบบ (ไม่เกินชั่วโมงละ 1 ครั้ง)

## วิธีติดตั้ง
```bash
uv sync
```
(หรือหากใช้ conda: `conda env create -f environment.yml`)

## ผู้จัดทำ
ธนากร ไชยรัตน์ 67114540244
