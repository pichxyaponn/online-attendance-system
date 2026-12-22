# ระบบเช็คชื่อเข้าเรียนออนไลน์ (Online Attendance System)

โปรเจกต์ประกอบ **ใบงานปฏิบัติการที่ 3 (Lab Sheet 03)** รายวิชา **01418472 การบูรณาการกระบวนการเชิงอไจล์และเดฟอ็อปส์ (Agile & DevOps Integration)**

- **ชื่อกลุ่ม / ชื่อทีม:** หิวข้าว
- **GitHub Repository:** https://github.com/pichxyaponn/online-attendance-system
- **GitHub Project Board (Public):** https://github.com/users/pichxyaponn/projects/11

## รายชื่อสมาชิกและบทบาท (สลับบทบาทจาก Lab 02)

| ลำดับ | ชื่อ-นามสกุล | รหัสนิสิต | บทบาท Lab 03 | บทบาทเดิม Lab 02 | GitHub |
|---:|---|---|---|---|---|
| 1 | พิชยพล ชัยปัญหา | `6740202400` | PO (Product Owner) | Developer | @pichxyaponn |
| 2 | ชายชาญ ใจใส่ | `6740200792` | SM (Scrum Master) | Developer | @tonhomfw-maker |
| 3 | เปรมศักดิ์ จงรุจิโรจน์ | `6740206724` | Dev (Developer) | Product Owner | _(รอยืนยัน)_ |
| 4 | ณภัทร บุตรเพ็ง | `6740200925` | Dev (Developer) | Scrum Master | @Naphat-boot |

> หมายเหตุ: ชื่อบัญชี GitHub ของลำดับที่ 3 (เปรมศักดิ์) ยังรออยู่ ส่วน `@Naphat-boot` ตอบรับ Collaborator แล้ว และ `@tonhomfw-maker` ส่งคำเชิญแล้ว (รอ Accept invitation)

## Sprint 1 Goal

> เมื่อจบ Sprint ที่ 1 ระบบเช็คชื่อจะต้องสามารถให้อาจารย์สร้างรหัส PIN ประจำคาบ นักศึกษากรอกรหัสเพื่อเช็คชื่อ และอาจารย์ดูรายชื่อผู้เข้าเรียนเบื้องต้น

## Product Backlog (ตาม Lab03เฉลย.docx)

> อ้างอิง User Stories, Story Points และ Sprint 1 จาก `Lab03เฉลย.docx` (แต้มโหวตปรับเป็น 4 คนให้ตรงขนาดกลุ่มหิวข้าว)

| Issue | User Story | Story Points | Status | Sprint |
|---|---|---:|---|---|
| #1 | อาจารย์สร้างรหัส PIN 6 หลักและตั้งเวลาถอยหลัง 15 นาที | 2 | In Progress | Sprint 1 |
| #2 | นักศึกษากรอกรหัสนักศึกษาและรหัส PIN 6 หลักเพื่อบันทึกการเช็คชื่อ | 3 | To Do | Sprint 1 |
| #3 | อาจารย์ดูตารางรายชื่อและยอดรวมผู้เข้าเรียนแบบเรียลไทม์ | 3 | To Do | Sprint 1 |
| #4 | ระบบตัดสถานะเป็น "มาสาย (Late)" อัตโนมัติหากเช็คชื่อเกิน 15 นาที | 5 | Backlog | Backlog |
| #5 | อาจารย์ส่งออก (Export) ข้อมูลการเข้าเรียนเป็นไฟล์ CSV | 5 | Backlog | Backlog |

- **Total Backlog Size:** 18 Story Points
- **Sprint 1 Planned Velocity:** 8 Story Points

## หมายเหตุโครงสร้างการจัดการโปรเจกต์ (Lab 03)

- คอลัมน์บอร์ด: `Backlog` → `To Do` → `In Progress` → `Testing` → `Done`
- ฟิลด์เพิ่มเติม: `Story Points` (ชนิด Number)
- ทุกการ์ดเชื่อมเป็น Issue จริง (`#1`–`#5`) พร้อมโครงสร้าง Markdown ครบ 3 ส่วน (`User Story`, `Acceptance Criteria`, `Technical Tasks`)
