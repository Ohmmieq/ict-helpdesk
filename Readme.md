# 🖥️ Nyeri County ICT Helpdesk System

A full-featured web-based IT support ticketing system developed for the **County Government of Nyeri, Kenya**. Built with PHP, SQLite, and vanilla CSS/JS — no frameworks required.

![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=flat&logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## 📸 Screenshots

> _Login Page · Admin Dashboard · Ticket Management · Reports_

---

## ✨ Features

### 👤 User (Staff)
- Submit IT support tickets with category, priority & description
- Track ticket status with a visual progress indicator
- See which ICT officer is assigned to their issue
- Comment back and forth with the ICT team
- Profile picture upload + account settings

### 🔧 ICT Officer
- View all assigned tickets sorted by priority
- Upcoming / Active ticket tab for quick triage
- Update ticket status (Open → In Progress → Resolved → Closed)
- Reassign tickets to other available officers
- Reply to users directly within the ticket thread

### 🛡️ Admin
- Full dashboard with live online user indicators (green dot)
- Assign tickets to ICT officers
- ICT Officer management (add, remove, reset passwords)
- View all users with department details
- 🔔 Real-time notification bell for new tickets (last 24h)
- **Reports & Analytics** — status charts, priority breakdown, department heatmap, officer performance, monthly volume trends, SLA breach alerts
- **Audit Log** — filterable record of all system actions with timestamps and IP addresses

### 🔐 System-wide
- Role-based access control (Admin / ICT Officer / User)
- **Remember Me** — persistent login for 30 days via secure tokens
- Profile picture upload with drag & drop
- Change password (signs out all remembered devices)
- Online presence tracking (last activity within 5 minutes)
- SLA breach detection (High: 4hrs, Medium: 24hrs, Low: 72hrs)

---

## 🗂️ Project Structure

```
ict-helpdesk/
├── database.db              # SQLite database (NOT committed to git)
└── public/
    ├── index.php            # Redirects to login
    ├── login.php            # Login with Remember Me
    ├── register.php         # New user registration
    ├── logout.php           # Clears session & remember token
    ├── dashboard.php        # Admin dashboard
    ├── tickets.php          # User ticket portal
    ├── my-assigned-tickets.php  # ICT Officer portal
    ├── reports.php          # Admin analytics & reports
    ├── audit-log.php        # Admin audit trail
    ├── settings.php         # Profile & password settings (all roles)
    ├── db.php               # SQLite PDO connection helper
    ├── audit.php            # Audit logging helper
    ├── images/
    │   └── nyeri-logo.png   # County Government of Nyeri logo
    └── uploads/
        └── avatars/         # User profile pictures (auto-created)
```

---

## ⚙️ Setup Instructions

### Requirements
- PHP 8.0+
- SQLite3 extension enabled (enabled by default on most PHP installs)
- A local server: [Laragon](https://laragon.org) (recommended), XAMPP, or WAMP

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/ict-helpdesk.git
cd ict-helpdesk
```

### 2. Set up the database
Open **DB Browser for SQLite**, create a new database at:
```
C:\laragon\www\ict-helpdesk\public\database.db
```
Then go to **Execute SQL**, paste the contents of `setup.sql` and click **Run**. Click **Write Changes**.

### 3. Add the logo
Place the Nyeri County Government logo at:
```
public/images/nyeri-logo.png
```

### 4. Run the project
Start Laragon and visit:
```
http://localhost/ict-helpdesk/public/login.php
```

### Default Admin Account
| Username | Password |
|----------|----------|
| `admin`  | _(set your own in DB Browser)_ |

> ⚠️ Change the default admin password immediately after first login.

---

## 🗄️ Database Schema

**Tables:** `users`, `tickets`, `ticket_replies`, `categories`, `remember_tokens`, `audit_log`

Key relationships:
- `tickets.user_id` → `users.id` (who submitted)
- `tickets.assigned_to` → `users.id` (ICT officer)
- `ticket_replies.ticket_id` → `tickets.id`

To recreate the schema from scratch, run `setup.sql` in DB Browser for SQLite.

---

## 🌐 Deployment

This system is designed for local/intranet deployment within county government offices. For external hosting:

1. Upload all files in `public/` to your hosting root
2. Place `database.db` one level above the public folder (or adjust the path in `db.php`)
3. Ensure the `uploads/avatars/` folder is writable by the web server
4. Recommended free hosts: [InfinityFree](https://infinityfree.com) or [HelioHost](https://heliohost.org)

> **Note:** For production deployment at county level, migrating from SQLite to MySQL/MariaDB is recommended for multi-user concurrency.

---

## 🔮 Planned Improvements
- [ ] Email notifications via PHPMailer (ticket assigned/resolved alerts)
- [ ] Ticket file attachments (screenshots)
- [ ] MySQL/MariaDB migration for production
- [ ] Mobile-responsive layout improvements
- [ ] Two-factor authentication (2FA)

---

## 👨‍💻 Developer

Developed as part of an internship application for the **County Government of Nyeri ICT Department**.

---

## 📄 License

MIT License — feel free to use and adapt for government or educational purposes.