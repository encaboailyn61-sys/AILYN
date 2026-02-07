# Teacher Files Library System - AI Coding Agent Instructions

## Project Overview
**Teacher Files Library System** is a centralized PHP-based digital system designed to organize, store, and manage academic and administrative files of teachers within an institution. The system allows teachers to upload, update, and archive important documents such as lesson plans, syllabi, teaching materials, reports, and other official files.

### Key Architecture
- **Server Stack**: PHP 5.1+, MySQL, Bootstrap 5
- **Session-Based Auth**: Two user roles (`admin`, `teacher`) stored in `$_SESSION['role']`
- **Template System**: `template/header.php` (sidebar navigation + session init), `template/footer.php` (JS utilities + monitoring)
- **Database**: Multiple tables: `tbl_materials` (files), `tbl_users` (teachers/admins), `tbl_bookmarks` (favorites)
- **File Management**: Category-based upload directories in `uploads/{lesson-plans,syllabi,exams,reports,teaching-materials,official-documents}/`

### System Goals
- Improve document accessibility and centralized storage
- Reduce loss and duplication of important files
- Support institutional compliance, audits, and accreditation
- Track file uploads, updates, and access via activity logs
- Enable file archiving by semester/school year

---

## Critical Patterns & Conventions

### 1. **Session & Auth Flow**
- Always check `session_status()` before `session_start()` to prevent duplicate warnings
- Role check pattern: `if (!isset($_SESSION['role']) || $_SESSION['role'] !== 'admin') { header('Location: login.php?redirect=...'); exit; }`
- Admin credentials (bootstrap): username=`admin`, password=`Admin@123`
- Test user for dev: username=`User1`, password=`12345`
- Default role is `'user'`; admins get `'admin'`

### 2. **Admin-Only Pages** (for School Administrators & Department Heads)
Pages that enforce admin role at the top:
- `admin_dashboard.php` - Master monitoring/management hub for files, users, and activity logs
- `export_table.php` - CSV export endpoint (takes `?table=materials|top_downloads|users`)
- `system_status.php` - JSON API for system health monitoring
- `monitoring_status.php` - JSON API for live dashboard metrics
- `upload_process.php` - Teachers upload files (with admin oversight)
- `user_action.php` - User promotion/demotion operations for teacher and admin roles

**Convention**: All admin endpoints return 302 redirect to `login.php?redirect=` on unauthorized access.

### 3. **Database Patterns**
- **Connection**: `$conn = new mysqli(...)` in `functions/dbcon.php`
- **Queries**: Always use prepared statements (`$stmt->bind_param()`) for user input
- **UTF-8**: `$conn->set_charset("utf8")` on connection
- **Common Tables**:
  - `tbl_materials`: `material_id, title, author, category, filename, filepath, download_count, is_downloaded, downloaded_at, created_at, uploaded_by`
  - `tbl_users`: `user_id, username, email, password, role, created_at` (roles: `admin`, `teacher`)
  - `tbl_bookmarks`: Teacher bookmarked materials

### 4. **File Upload/Download**
- File uploads handled by `upload_process.php` (can be restricted to admins or allow teachers based on settings)
- Files stored with category-based directory structure: `uploads/{category}/{filename}`
- Categories: lesson-plans, syllabi, exams, reports, teaching-materials, official-documents
- Download tracking: `is_downloaded` flag and `downloaded_at` timestamp update on first download
- File existence verified in dashboard via `file_exists($filepath)` checks
- Missing files tracked as admin alert in `admin_dashboard.php`

### 5. **Admin Dashboard Monitoring**
The `admin_dashboard.php` page displays:
- **System Health**: Overall status (good/warning/critical) + 6 component cards (Database, FileSystem, Materials, Users, Downloads, Maintenance)
- **Tables** (with client-side filtering, pagination, CSV export):
  - Recent Materials (100 rows, searchable by title/category)
  - Top Downloads (sorted by count DESC)
  - Users (searchable, role badges, promote/demote actions)
- **Real-Time Alerts**: Missing files, low disk space, offline components
- **Auto-Refresh**: JavaScript polling `system_status.php` every 30 seconds

**Key Files Involved**: `admin_dashboard.php` (display logic), `system_status.php` (health metrics), `template/footer.php` (JS polling)

### 6. **Table Control System** (Client-Side)
`template/footer.php` provides `initializeTableControls(tableId, searchInputId, pageSizeId, pagerId, infoId, exportBtnId)`:
- Real-time search across visible table cells
- Pagination with adjustable page size (10/25/50)
- CSV export via hidden form POST to `export_table.php`
- Used on `admin_dashboard.php` for all three tables

**How It Works**:
```php
<!-- In footer.php -->
<script>
  document.addEventListener('DOMContentLoaded', function() {
    initializeTableControls('#table_materials', '#mat_search', '#mat_page_size', '#mat_pager', '#mat_info', '#mat_export');
  });
</script>
```

### 7. **Navigation & UI**
- Sidebar template in `template/header.php` shows conditionally based on `$_SESSION['role']`
- Admin Dashboard link only visible if `role === 'admin'`
- Navigation updated for Teacher Files: "Search Files", "Browse by Category", "Upload/Download Files"
- Emoji icons used throughout (🏠 Home, ⚙️ Admin Dashboard, 🔎 Search Files, 📂 Browse, 📄 Upload/Download)
- Gray theme CSS in `css/gray-theme.css` (overrides Bootstrap defaults)
- Responsive design: adjust for mobile (max-width: 576px, 768px)

---

## Common Tasks & Workflows

### Adding a New Admin Feature
1. Create new PHP file with role check at top (copy pattern from `admin_dashboard.php`)
2. Include `template/header.php` for sidebar + session init
3. Include `functions/dbcon.php` for DB access
4. Include `template/footer.php` at bottom for JS utilities
5. Add sidebar link in `template/header.php` within admin role check

### Creating a CSV Export Endpoint
- Add new case to `export_table.php` switch statement (`?table=newname`)
- Query data, build column array, use `fputcsv()` for output
- Enforce admin role check at top
- Example tables: `materials` (9 cols), `top_downloads` (5 cols), `users` (5 cols)

### Adding System Monitoring Metric
1. Calculate metric in `system_status.php` (add to `$components` array)
2. Return in JSON response under relevant component
3. Update `template/footer.php` `updateSystemStatusDisplay()` to render new metric
4. Add alert generation logic if threshold breached

### Handling Missing Files
- Dashboard auto-detects via `file_exists($filepath)` check on each material row
- Increments `$stats['missing_files']` counter
- Admin alerts show count and list material IDs for remediation
- Files tracked in both `filepath` column and physical filesystem

---

## Data Flow Examples

### User Login Flow
1. User submits form to `login.php` (GET) or `functions/auth.php` (POST)
2. `auth.php` validates username/password (hashed or plaintext fallback)
3. Sets `$_SESSION['user_id']`, `$_SESSION['username']`, `$_SESSION['role']`
4. Redirects to `dashboard.php`
5. All subsequent pages check `$_SESSION['role']` for access

### Material Download Flow
1. User navigates `search_materials.php` or `browse_category.php`
2. Clicks download link to `download.php?material_id=X`
3. `download.php` validates login, updates `is_downloaded=1` and `downloaded_at=NOW()`, increments `download_count`
4. Serves file via `readfile($filepath)` with appropriate headers
5. Count appears in admin dashboard Top Downloads within 30 seconds (next poll)

### Admin Table Export
1. Admin clicks "CSV" button on admin dashboard
2. JavaScript sets `data-table` attribute and submits hidden form to `export_table.php`
3. `export_table.php` validates admin role, queries requested table, outputs CSV
4. Browser downloads file as `{table}.csv`

---

## Testing & Debugging

### Quick Test Setup
- Admin user: `admin` / `Admin@123`
- Test user: `User1` / `12345`
- Bootstrap admin on first login with those credentials if `role` column missing
- Check `scripts/create_tbl_users.php` for initial table schema

### Common Issues
| Issue | Diagnosis | Fix |
|-------|-----------|-----|
| Admin link not appearing | Role not set in session | Check `auth.php` sets `$_SESSION['role']` correctly |
| Files marked missing | Filepath not matching actual location | Verify `uploads/` directory exists with category subfolders |
| CSV export returns 404 | Admin role check failing | Confirm session role is `'admin'` (exact string match) |
| Table controls not filtering | Footer.php not included | Ensure `template/footer.php` at bottom of page before `</body>` |

---

## Key Files by Responsibility

| File | Purpose |
|------|---------|
| `admin_dashboard.php` | Master admin hub: tables, alerts, statistics |
| `system_status.php` | JSON endpoint: system health metrics (DB, filesystem, materials, users) |
| `monitoring_status.php` | JSON endpoint: live dashboard counters (downloads, materials, users) |
| `export_table.php` | CSV generation for admin tables |
| `template/header.php` | Session init, sidebar nav with role-based visibility |
| `template/footer.php` | JS utilities: table controls, system status polling, monitoring updater |
| `functions/auth.php` | Login validation, role assignment, bootstrap admin |
| `functions/dbcon.php` | MySQL connection setup |
| `upload_process.php` | Material upload (admin-only) with file storage |
| `download.php` | File serving + download tracking |

---

## Extending the System

### Adding a New Category
1. Create directory in `uploads/{new_category}/`
2. Add file `category_{NewCategory}.php` (copy from existing category file)
3. Update browse dropdown in relevant files if needed

### Adding a New User Role
1. Modify `role` ENUM in `tbl_users` to include new role
2. Update role checks throughout codebase (grep for `=== 'admin'`)
3. Add sidebar visibility logic in `template/header.php`
4. Consider impact on `admin_dashboard.php` access control

### Creating New Admin Dashboard Section
1. Add query to `admin_dashboard.php` to fetch required data
2. Create HTML section with table or metrics display
3. If table needed: initialize with `initializeTableControls()` in footer
4. If real-time updates needed: add metric calculation to `system_status.php` or `monitoring_status.php`
5. Update polling handler in `template/footer.php` to display new metric
