# 🔧 IT Helpdesk & Repair System
### ระบบแจ้งซ่อมอุปกรณ์สำนักงานในองค์กร

ระบบจัดการคำขอซ่อมอุปกรณ์สำนักงาน สำหรับพนักงานแจ้งปัญหา ช่างติดตามงาน และผู้บริหารดูภาพรวม — ทั้งหมดในหน้าเดียว ไม่ต้องติดตั้งเพิ่ม

![Submit Form](https://github.com/user-attachments/assets/40ebe9b8-e7ae-4258-b7c2-d2eb2d8c82f5)

---

## ✨ Features

| Feature | รายละเอียด |
|---|---|
| 🔧 **แจ้งซ่อม** | กรอกฟอร์ม → ระบบออก Ticket ID อัตโนมัติ + ส่งอีเมลยืนยัน |
| 🔍 **ติดตามสถานะ** | ค้นหาด้วย Ticket ID หรือชื่อ → แสดง Timeline ความคืบหน้า |
| ⚙️ **Admin Panel** | จัดการคำขอทั้งหมด อัปเดตสถานะ + ระบบแจ้งอีเมลอัตโนมัติ |
| 📊 **Dashboard** | KPI Cards + Bar Chart สถิติตามแผนก/อุปกรณ์ + Export CSV |

---

## 📸 Screenshots

<table>
  <tr>
    <td><b>🔍 ติดตามสถานะ</b></td>
    <td><b>⚙️ Admin Panel</b></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/a2cd7308-7bc7-42de-b8d5-4b1eeacbb6b9" /></td>
    <td><img src="https://github.com/user-attachments/assets/aec6adfd-ee5b-482f-a6b1-d3342673ed62" /></td>
  </tr>
  <tr>
    <td colspan="2"><b>📊 Dashboard</b></td>
  </tr>
  <tr>
    <td colspan="2"><img src="https://github.com/user-attachments/assets/c5533034-38ca-4b6b-8534-09cbebc74a83" /></td>
  </tr>
</table>

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript |
| Backend | Google Apps Script (Web App) |
| Database | Google Sheets (3 sheets) |
| Email | GAS MailApp |
| Hosting | Static HTML — Netlify / GitHub Pages |

---

## 🗄️ Database Schema (Google Sheets)

**Sheet: `RepairRequests`**
```
TicketID | Timestamp | SubmitterName | Department | Email
EquipmentType | ProblemDetail | Urgency | Status | TechnicianNote | UpdatedAt | UpdatedBy
```

**Sheet: `StatusLog`**
```
LogID | TicketID | OldStatus | NewStatus | ChangedAt | ChangedBy | Remark
```

**Sheet: `Config`**
```
Category | Value | SortOrder | IsActive
```

---

## 🚀 Setup

### 1. Google Sheets
สร้าง Google Sheets ใหม่ → เพิ่ม 3 sheets พร้อม Header ตาม schema ด้านบน

### 2. Google Apps Script
1. เปิด Sheets → **Extensions → Apps Script**
2. วาง `Code.gs` ลงไป
3. แก้ไข `SPREADSHEET_ID`:
```javascript
const SPREADSHEET_ID = 'YOUR_SPREADSHEET_ID_HERE';
```
4. ตั้ง Script Property `ADMIN_PASS` = รหัสผ่าน Admin
5. **Deploy → New deployment → Web App**
   - Execute as: **Me**
   - Who has access: **Anyone**
6. คัดลอก Web App URL

### 3. Frontend
แก้ไข `API_URL` ใน `index.html`:
```javascript
const API_URL = 'YOUR_WEB_APP_URL_HERE';
```

### 4. เปิดใช้งาน
เปิด `index.html` ในเบราว์เซอร์ได้เลย — ไม่ต้องติดตั้ง server

---

## 🔌 API Endpoints

### GET
| Action | Parameters | Description |
|---|---|---|
| `getConfig` | — | ดึง dropdown options |
| `getRequests` | `status`, `dept`, `date` | ดึงคำขอซ่อมทั้งหมด |
| `getRequestById` | `ticketId` | ดึงข้อมูล Ticket เดียว |
| `getStatusLog` | `ticketId` | ดึงประวัติสถานะ |
| `getDashboard` | `from`, `to` | ดึงข้อมูล KPI + สถิติ |

### POST (JSON body)
| Action | Required Fields | Description |
|---|---|---|
| `submitRequest` | name, dept, email, equip, detail, urgency | สร้าง Ticket ใหม่ |
| `updateStatus` | ticketId, newStatus, changedBy, passphrase | อัปเดตสถานะ (Admin) |

---

## 📁 Project Structure

```
IT-Helpdesk-Repair-System/
├── index.html      ← Frontend ทั้งหมด (HTML + CSS + JS)
└── Code.gs         ← Google Apps Script Backend
```

---

## 📄 License

MIT License — Free to use and modify

---

<p align="center">Built with ❤️ using Google Apps Script + Tailwind CSS</p>
