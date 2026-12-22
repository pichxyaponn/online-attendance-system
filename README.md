# ระบบเช็คชื่อเข้าเรียนออนไลน์ (Online Attendance System)

โปรเจกต์ประกอบ **ใบงานปฏิบัติการที่ 3 (Lab Sheet 03)** รายวิชา **01418472 การบูรณาการกระบวนการเชิงอไจล์และเดฟอ็อปส์ (Agile & DevOps Integration)**

- **ชื่อกลุ่ม / ชื่อทีม:** หิวข้าว
- **GitHub Repository:** https://github.com/pichxyaponn/online-attendance-system
- **GitHub Project Board (Public):** https://github.com/users/pichxyaponn/projects/11

## รายชื่อสมาชิกและบทบาท (สลับบทบาทจาก Lab 02)

| ลำดับ | ชื่อ-นามสกุล | รหัสนิสิต | บทบาท Lab 03 | บทบาทเดิม Lab 02 | GitHub |
|---:|---|---|---|---|---|
| 1 | พิชยพล ชัยปัญหา | `6740202400` | PO (Product Owner) | Developer | @pichxyaponn |
| 2 | ชายชาญ ใจใส่ | `6740200792` | SM (Scrum Master) | Developer | _(รอยืนยัน)_ |
| 3 | เปรมศักดิ์ จงรุจิโรจน์ | `6740206724` | Dev (Developer) | Product Owner | _(รอยืนยัน)_ |
| 4 | ณภัทร บุตรเพ็ง | `6740200925` | Dev (Developer) | Scrum Master | @Naphat-boot |

> หมายเหตุ: ชื่อบัญชี GitHub ของสมาชิกคนที่ 2–4 และบทบาท SM ของลำดับที่ 2 รอยืนยันก่อนเชิญเป็น Collaborator และมอบหมายงานครบทุกการ์ด

## Sprint 1 Goal

> เมื่อจบ Sprint ที่ 1 ระบบเช็คชื่อจะต้องสามารถให้อาจารย์เปิดรอบเช็คชื่อด้วยรหัส PIN 6 หลัก ให้นักศึกษากรอกรหัส PIN เพื่อเช็คชื่อ และให้อาจารย์ปิดรอบพร้อมรีเซ็ตรหัส PIN ได้ใช้งานจริง

## Product Backlog (ร่างจากกรณีศึกษาในสไลด์ Lab 03)

> ค่าแต้ม Story Points ด้านล่างเป็น **ร่างข้อเสนอแนะ (Draft)** สำหรับอ้างอิงเบื้องต้น สามารถปรับตามมติการโหวต Planning Poker จริงของกลุ่มหรืออัปเดตให้ตรงกับ User Stories จาก Lab 02 ได้ทันที

| Issue | User Story | Story Points (Draft) | Status | Sprint |
|---|---|---:|---|---|
| #1 | อาจารย์สร้างรหัส PIN 6 หลักเปิดรอบเช็คชื่อ | 2 | In Progress | Sprint 1 |
| #2 | นักศึกษากรอกรหัส PIN 6 หลักเพื่อเช็คชื่อ | 3 | To Do | Sprint 1 |
| #3 | อาจารย์ปิดรอบเช็คชื่อและรีเซ็ตรหัส PIN | 2 | To Do | Sprint 1 |
| #4 | อาจารย์ดูสรุปรายชื่อและส่งออกไฟล์ CSV | 5 | Backlog | Backlog |
| #5 | นักศึกษาดูประวัติการเข้าเรียนของตนเอง | 2 | Backlog | Backlog |

- **Total Backlog Size:** 14 Story Points
- **Sprint 1 Planned Velocity:** 7 Story Points

## หมายเหตุโครงสร้างการจัดการโปรเจกต์ (Lab 03)

- คอลัมน์บอร์ด: `Backlog` → `To Do` → `In Progress` → `Testing` → `Done`
- ฟิลด์เพิ่มเติม: `Story Points` (ชนิด Number)
- ทุกการ์ดเชื่อมเป็น Issue จริง (`#1`–`#5`) พร้อมโครงสร้าง Markdown ครบ 3 ส่วน (`User Story`, `Acceptance Criteria`, `Technical Tasks`)
