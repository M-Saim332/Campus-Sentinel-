# 🛡️ Campus Sentinel

**Campus Sentinel** is a comprehensive campus security and access management system built with **ASP.NET Core Razor Pages** and **Entity Framework Core**, backed by a **SQLite** database. It provides an all-in-one solution for managing campus security operations — tracking people entering/leaving campus, handling security incidents, scheduling guards, and issuing challans (fines) for violations.

The system implements **Role-Based Access Control (RBAC)**, distinguishing between **Administrators** (who configure the system and oversee operations) and **Security Guards** (who perform daily tasks such as logging incidents and monitoring access).

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Default Login Credentials](#-default-login-credentials)
- [License](#-license)

---

## ✨ Features

### 🔐 Authentication & Authorization
- Cookie-based authentication
- Two roles: `Admin` and `SecurityGuard`
- Admin-only access for creating, editing, and deleting users
- Route protection via ASP.NET Core conventions

### 🪪 Identity Management (TPH Architecture)
- Uses Table-Per-Hierarchy (TPH) for the `User` model with a `Role` discriminator
- **Admin** — full system access
- **SecurityGuard** — associated with shifts and daily operations
- Tracks **Students**, **Staff**, and **Visitors**, each identified via a `QrCodeId` (or `TemporaryQrCodeId` for visitors)

### 🎫 Challan Module (Fines/Violations)
- Issue fines by scanning a QR code, automatically resolved to a Student, Staff, or Visitor
- Restrict-delete cascading to prevent orphaned challan records
- Status tracking: `Pending`, `Paid`, `Disputed`, `Cancelled`

### 🚨 Security Incidents
- Log incidents with title, description, severity, location, and reporting guard
- Add supplementary notes/updates to ongoing investigations

### 🚪 Access & Blacklist Management
- Access logs for successful/failed entry-exit attempts at campus zones (Main Gate, Library Block, etc.)
- Blacklist logs for unauthorized access attempts by blacklisted individuals

### 🗓️ Guard Scheduling & Shift Swapping
- Admins assign guards to shifts and zones
- Guards can request shift swaps, subject to Admin approval/rejection

### 🔔 Notification System
- Customizable notification templates for events (e.g., Blacklist Alert, Incident Logged)
- Multiple channels: Email, In-App
- User-configurable notification preferences
- Full notification logging

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core (.NET, C# 13 features) |
| UI | Razor Pages (server-side rendered) |
| Database | SQLite (`campussentinel.db`) |
| ORM | Entity Framework Core (Fluent API, TPH, indexing) |
| Architecture | SOLID principles with Repository & Service layers (`IRepository<T>`, `IChallanService`, `IAuthService`) |
| Frontend | HTML, CSS, JavaScript |

Database schemas, indexes, static data (zones, templates, settings), and default Admin users are automatically seeded on startup.

---

## 📁 Project Structure

```
Campus-Sentinel/
├── Data/            # EF Core ApplicationDbContext
├── Models/          # Domain models representing the database schema
├── Pages/           # Razor Pages UI (Admin, Auth, Incidents, etc.)
├── Repositories/     # Generic and specific data access repositories
├── Services/         # Business logic (ChallanService, AuthService, notifications)
├── Migrations/       # EF Core database migrations
├── Database/         # Database-related resources
├── wwwroot/          # Static assets (CSS, JS, images)
├── Program.cs         # App configuration, DI registration, pipeline setup
└── appsettings.json   # Application configuration
```

---

## 🚀 Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download) installed

### Run the project

1. Clone the repository:
   ```bash
   git clone https://github.com/M-Saim332/Campus-Sentinel.git
   cd Campus-Sentinel
   ```
2. Restore dependencies:
   ```bash
   dotnet restore
   ```
3. Run the application (the SQLite database auto-creates and seeds data on first launch):
   ```bash
   dotnet run
   ```
4. Open the application URL shown in your terminal in a browser and log in with the default seeded Admin credentials below.

---

## 🔑 Default Login Credentials

| Username | Password |
|---|---|
| `admin` | `admin123` |
| `hassan` | `hassan123` |

> ⚠️ These are default seeded credentials for development/testing. Change them before any real-world deployment.

---

## 📄 License

This project was built as a 2nd semester academic project. No license has been specified in the repository — check with the repo owner ([M-Saim332](https://github.com/M-Saim332)) before reuse.
