# AttendCloud — Cloud-Based Student Attendance System

A full-stack, zero-dependency, cloud-ready student attendance web application built with **PHP 8.2 REST API**, **stateless HMAC-SHA256 JWT authentication**, **SQLite / MySQL dual database support**, and a responsive **Vanilla ES6 Single-Page Application** with pure-SVG analytics charts and a self-contained ISO/IEC 18004 QR code generator.

## Features

- **Role-Based Access Control (Admin · Teacher · Student)**
  - **Admin**: System-wide KPI dashboard, course CRUD & instructor assignment, roster enrollment, user management, bulk CSV student import, and reports.
  - **Teacher**: Assigned course dashboards, rapid manual roll call (`Present` / `Late` / `Absent` / `Excused` with bulk actions & notes), live expiring QR check-in launcher, course analytics & CSV export.
  - **Student**: Personal attendance percentages per course, low-attendance warnings, complete session history log, CSV export, and instant QR / 6-character PIN check-in.
- **Live QR Code & PIN Check-In**: Generates scannable QR codes (pure JS, offline-capable) and expiring 6-character session PINs with one-click rotation and live check-in counts.
- **Analytics & Low-Attendance Alerts**: Trend area chart, status donut breakdown, automatic flagging of students below course minimum thresholds (default 75%), printable report layout, and CSV export (formula-injection protected).
- **Cloud-Ready Architecture**:
  - Stateless JWT tokens (horizontally scalable with no sticky sessions).
  - Switch from zero-config **SQLite** to managed **MySQL / MariaDB** (AWS RDS, Railway, Aiven, PlanetScale, XAMPP) via `.env`.
  - Ready-to-deploy `Dockerfile` and `docker-compose.yml`.

## Demo Credentials

The database auto-initializes and seeds 4 courses, 15 students, 2 instructors, 1 admin, and 32 historical attendance sessions on first request.

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@attendcloud.edu` | `Admin@123` |
| Teacher | `sarah.chen@attendcloud.edu` | `Teacher@123` |
| Teacher | `david.patel@attendcloud.edu` | `Teacher@123` |
| Student | `maya.lin@attendcloud.edu` | `Student@123` |

## Run Locally (Instant — Zero Setup)

Using the PHP binary already included with XAMPP:

```powershell
cd C:\Users\navee\.gemini\antigravity\scratch\cloud-attendance-system
C:\xampp\php\php.exe -S 127.0.0.1:8080 -t public public/router.php
```

Then open **http://127.0.0.1:8080** in your browser.

### Optional: Run via XAMPP Apache + MySQL
1. Copy or symlink this folder into `C:\xampp\htdocs\cloud-attendance-system`.
2. Enable `mod_rewrite` in Apache (enabled by default in XAMPP).
3. Visit `http://localhost/cloud-attendance-system/public/`.
4. To use MySQL instead of SQLite, import `database/schema.mysql.sql`, copy `.env.example` to `.env`, and set `DB_DRIVER=mysql` with your MySQL credentials.

## Deploy to the Cloud (Docker / Render / Railway)

```bash
docker compose up --build -d
```

For PaaS hosts (Render, Railway, Fly.io, Google Cloud Run), deploy the included `Dockerfile` and configure the environment variables shown in `.env.example` (`DB_DRIVER=mysql`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, `JWT_SECRET`, `CLOUD_REGION`).

## REST API Overview

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `GET` | `/api/health` | Public | Cloud health, region & DB driver |
| `POST` | `/api/auth/login` | Public | Authenticate & issue JWT |
| `POST` | `/api/auth/register` | Public | Student self-registration |
| `GET` | `/api/auth/me` | Auth | Current user profile |
| `GET` | `/api/dashboard` | Auth | Role-aware KPIs, trends & alerts |
| `GET/POST` | `/api/users` | Admin/Teacher | List or create users |
| `PUT/DELETE` | `/api/users/{id}` | Admin | Update or delete user |
| `POST` | `/api/users/import` | Admin | Bulk CSV student import |
| `GET/POST` | `/api/courses` | Auth / Admin | List or create courses |
| `GET/POST` | `/api/courses/{id}/enroll` | Staff | Manage student enrollment |
| `GET/POST` | `/api/courses/{id}/sessions` | Staff | List or create manual/QR sessions |
| `GET` | `/api/sessions/{id}` | Staff | Session details & roster |
| `PUT` | `/api/sessions/{id}/records` | Staff | Bulk save manual roll call |
| `POST` | `/api/sessions/{id}/qr/refresh` | Staff | Rotate QR token & PIN |
| `POST` | `/api/sessions/{id}/qr/close` | Staff | Expire QR session |
| `GET` | `/api/qr/active` | Auth | Active live QR sessions |
| `POST` | `/api/qr/checkin` | Student | Check in via QR token or PIN |
| `GET` | `/api/reports/summary` | Staff | Filterable attendance analytics |
| `GET` | `/api/reports/export` | Staff | Download CSV report |
| `GET` | `/api/student/history` | Student | Personal attendance history |
| `GET` | `/api/student/export` | Student | Download personal CSV report |
