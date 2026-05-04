# TraceTrack – Campus Lost & Found System

## Project Structure

```
tracetrack/
├── config/
│   ├── database.php       # DB connection (PDO)
│   └── setup.sql          # Run this first in MySQL Workbench
├── classes/
│   ├── Auth.php           # Session management
│   └── User.php           # User model (register, login, OOP)
├── pages/
│   ├── login.php          # Sign in page
│   ├── register.php       # Registration page
│   ├── dashboard.php      # Main dashboard (user + admin views)
│   └── logout.php         # Session destroy & redirect
└── assets/
    └── css/
        └── style.css      # Full navy-blue theme stylesheet
```

## Setup Instructions

1. **Database**
   - Open MySQL Workbench
   - Run `config/setup.sql` to create the database and tables
   - A default admin account is created:
     - Email: `admin@tracetrack.edu.ph`
     - Password: `Admin@1234` ← change this immediately

2. **Web Server**
   - Place the `tracetrack/` folder inside your `htdocs` (XAMPP) or `www` (WAMP)
   - Access via: `http://localhost/tracetrack/pages/login.php`

3. **Database Config**
   - Edit `config/database.php` and update:
     - `$host`, `$username`, `$password` if different from defaults

## Default Admin Login
- **Email:** admin@tracetrack.edu.ph
- **$password = "tracetracker123";

# 🔐 TraceTrack Super Admin Implementation Guide

## ✅ Implementation Complete

The super admin feature has been fully implemented with **clear separation** between regular admin and super admin roles.

---

## 📋 What Was Implemented

### 1. **Database Schema Updates** (`SUPER_ADMIN_SETUP.sql`)
- ✅ Added `super_admin` role to USERS table enum
- ✅ Created `AUDIT_LOG` table for tracking admin actions
- ✅ Created `SYSTEM_CONFIG` table for system settings
- ✅ Created `MAINTENANCE_LOG` table (optional)
- ✅ Created default super admin account: `super@tracetrack.edu.ph` / `password`

### 2. **Updated Helper Functions** (`helpers/auth_helper.php`)
- ✅ `isSuperAdmin()` — Check if user is super admin
- ✅ `requireSuperAdmin()` — Enforce super admin access
- ✅ Updated `requireAdmin()` — Now accepts both 'admin' and 'super_admin' (super admin inherits admin rights)
- ✅ `logAction()` — Audit trail function

### 3. **Updated Core Files**
- ✅ `autoload.php` — Added maintenance mode check (blocks non-super-admins if enabled)
- ✅ `views/layout.php` — Added separate super admin menu

### 4. **Super Admin Controllers** (`controllers/super_admin/`)
- ✅ `audit_log.php` — Retrieve and paginate audit logs
- ✅ `system_config.php` — Get/update system settings (site name, email, upload size, expiry days)
- ✅ `maintenance.php` — Toggle maintenance mode ON/OFF
- ✅ `hard_delete.php` — Permanently delete users, items, or claims
- ✅ `backup.php` — Download database backup (SQL)
- ✅ `password_reset.php` — Reset any user's password
- ✅ `announcement.php` — Set/get global system announcement

### 5. **Super Admin Views** (`views/super_admin/`)
- ✅ `index.php` — Super admin dashboard with system stats
- ✅ `audit_log.php` — View detailed audit trail
- ✅ `system_config.php` — Edit system settings form
- ✅ `maintenance.php` — Maintenance mode toggle UI
- ✅ `backup.php` — Database backup download page
- ✅ `password_reset.php` — Reset user passwords form
- ✅ `announcement.php` — Global announcement form

---

## 🚀 Quick Start Guide

### Step 1: Run Database Setup

Execute all SQL statements from **`SUPER_ADMIN_SETUP.sql`**:

```sql
-- Copy and paste the entire content of SUPER_ADMIN_SETUP.sql
-- into your database client (phpMyAdmin, DBeaver, MySQL CLI, etc.)
```

**Or from MySQL CLI:**
```bash
mysql -u [username] -p [database_name] < SUPER_ADMIN_SETUP.sql
```

### Step 2: Log In as Super Admin

**Credentials:**
- Email: `super@tracetrack.edu.ph`
- Password: `password`

### Step 3: CHANGE THE DEFAULT PASSWORD!

1. Log in with the above credentials
2. Go to **Settings → My Profile**
3. Change your password immediately

### Step 4: Access Super Admin Dashboard

In the left sidebar, you'll see a new **"Super Admin"** section with:
- Super Dashboard
- Audit Log
- System Config
- Maintenance Mode
- Backup Database
- Reset Passwords
- Global Announcement

---

## 🔓 Role Permissions

### **Regular User** (role = 'student', 'faculty')
- Browse items
- Report lost/found items
- Make claims
- View notifications
- Cannot access admin features

### **Regular Admin** (role = 'admin')
- ✅ Do all user actions
- ✅ Approve/reject item reports
- ✅ Manage claims
- ✅ Manage deletion requests
- ✅ Manage users
- ✅ View statistics
- ❌ **Cannot access super admin features**

### **Super Admin** (role = 'super_admin')
- ✅ Do all admin actions (inherits admin rights)
- ✅ Do all super admin actions:
  - View audit logs of ALL actions
  - Edit system configuration
  - Toggle maintenance mode
  - Reset any user's password
  - Hard delete records (users, items, claims)
  - Download database backups
  - Set global announcements
  - View system statistics
- ✅ Access both **Admin** and **Super Admin** menus

---

## 🛡️ Security Features

### Protected Routes
- All super admin controllers call `requireSuperAdmin()` at the start
- All super admin views check role before rendering
- All sensitive operations require CSRF token validation

### Audit Trail
Every admin action is logged with:
- User who performed it
- Action type
- Details
- IP address
- Timestamp

### Super Admin Account Protection
- Super admin accounts **cannot be deleted** via hard delete
- Cannot reset other super admin passwords (only own password)
- Super admin role is the **only** role that can access sensitive features

### Maintenance Mode
- When enabled, blocks **all non-super-admin users**
- Super admins can still access the system
- Auth pages (login/logout) remain available for super admins

---

## 📁 File Structure

```
tracetrack_final/
├── helpers/
│   └── auth_helper.php (UPDATED)
├── controllers/
│   └── super_admin/
│       ├── audit_log.php (NEW)
│       ├── hard_delete.php (NEW)
│       ├── system_config.php (NEW)
│       ├── maintenance.php (NEW)
│       ├── backup.php (NEW)
│       ├── password_reset.php (NEW)
│       └── announcement.php (NEW)
├── views/
│   ├── layout.php (UPDATED)
│   └── super_admin/
│       ├── index.php (NEW)
│       ├── audit_log.php (NEW)
│       ├── system_config.php (NEW)
│       ├── maintenance.php (NEW)
│       ├── backup.php (NEW)
│       ├── password_reset.php (NEW)
│       └── announcement.php (NEW)
├── autoload.php (UPDATED)
└── SUPER_ADMIN_SETUP.sql (NEW)
```

---

## 💡 Usage Examples

### Example 1: View Audit Log
1. Log in as super admin
2. Click **Super Admin → Audit Log**
3. See paginated list of all admin actions

### Example 2: Enable Maintenance Mode
1. Go to **Super Admin → Maintenance Mode**
2. Click "Turn ON"
3. Regular users get blocked, only super admins can access
4. Admins will see maintenance message instead of dashboard

### Example 3: Reset a User's Password
1. Go to **Super Admin → Reset Passwords**
2. Select user from dropdown
3. Enter new password (min 8 chars)
4. Click "Reset Password"
5. User can log in with new password

### Example 4: Download Database Backup
1. Go to **Super Admin → Backup Database**
2. Click "Download Backup Now"
3. Browser downloads `tracetrack_backup_YYYY-MM-DD_HH-MM-SS.sql`
4. Store safely in secure location

### Example 5: Hard Delete a Record
- Use the controllers directly (no UI provided for safety)
- POST to `/controllers/super_admin/hard_delete.php`
- Parameters: `type` (user/item/claim), `id`, `csrf_token`

---

## ⚠️ Important Warnings

### 1. Default Password
The default super admin password is `password`. **Change it immediately** after first login.

### 2. Database Backups
Keep backups in a **secure location** outside the web root. They contain:
- User data (hashed passwords)
- Item reports
- Claims and interactions
- Complete system state

### 3. Maintenance Mode
Only use when truly needed. When enabled:
- Regular users **cannot** access the system
- They see: "System Under Maintenance"
- Only super admins can work

### 4. Hard Delete
Hard delete is **permanent** and cannot be undone. No soft delete, no recovery.
- Use cautiously
- Consider if you meant to soft-delete instead
- Creates audit log entry

---

## 🔧 Troubleshooting

### Q: Super admin menu not showing?
**A:** Ensure:
- User role is exactly `'super_admin'` (check USERS table)
- Tables were created (`AUDIT_LOG`, `SYSTEM_CONFIG`)
- Logged out and back in to refresh session

### Q: "Invalid security token" errors?
**A:** Make sure `csrf_field()` is in forms:
```php
<?= csrf_field() ?>
```

### Q: Maintenance mode not blocking users?
**A:** Check `SYSTEM_CONFIG` table:
```sql
SELECT * FROM SYSTEM_CONFIG WHERE config_key = 'maintenance_mode';
```
Should be `1` for ON, `0` for OFF.

### Q: Database backup fails?
**A:** Ensure:
- MySQL/MariaDB is installed on server
- Database credentials in `config/database.php` are correct
- User has `mysqldump` permission

### Q: Can't reset super admin password?
**A:** By design, super admins can only reset their own password:
1. Log in as that super admin
2. Go to Settings → My Profile
3. Change password there

---

## 📝 Next Steps (Optional)

### Consider Adding:
1. **API endpoints** for mobile app integration
2. **Role-based access control (RBAC)** for more granular permissions
3. **Two-factor authentication (2FA)** for super admin
4. **Session management** to log out super admin sessions
5. **IP whitelist** to restrict super admin access
6. **Rate limiting** on sensitive endpoints

### Best Practices:
- Review audit logs regularly
- Create super admin backup accounts
- Enable maintenance mode before updates
- Download backups weekly
- Test backup restoration process

---

## ✅ Verification Checklist

- [ ] SQL setup script executed successfully
- [ ] Can log in as super admin (super@tracetrack.edu.ph)
- [ ] Super admin password changed
- [ ] Super admin menu visible in sidebar
- [ ] Regular admin menu still visible for admin users
- [ ] Regular admins cannot see super admin menu
- [ ] Audit log records actions
- [ ] System config can be edited
- [ ] Maintenance mode can be toggled
- [ ] Database backup can be downloaded
- [ ] User passwords can be reset
- [ ] Global announcements can be set

---

## 📞 Support

If you encounter issues:
1. Check error logs in `error_log` file
2. Verify database tables exist: `SHOW TABLES;`
3. Verify enum values: `DESCRIBE USERS;`
4. Test with simple SQL queries
5. Ensure PHP PDO extension is enabled

---

**Implementation Date:** April 30, 2026  
**Version:** 1.0  
**Status:** ✅ Ready for Production



## Tech Stack
- **Backend:** PHP 8+ (OOP, separate class files)
- **Database:** MySQL via PDO
- **Frontend:** HTML/CSS (no framework, fully custom)
- **API Layer:** JSON + REST (to be added)
- **Architecture:** OOP with one class per file
