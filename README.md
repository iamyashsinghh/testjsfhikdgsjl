# 📚 InstiKit Premium — School ERP SaaS: Complete Project Documentation

## 1. Project Overview

| Field | Details |
|---|---|
| **Product** | InstiKit Premium — School ERP |
| **Author** | ScriptMint (`hello@scriptmint.com`) |
| **Version** | 5.5 (Released 16 Dec 2025) |
| **First Release** | 13 July 2018 |
| **Demo** | [demo.instikit.com](https://demo.instikit.com) |
| **Architecture** | Multi-tenant SaaS (Team/Organization scoped) |

### Tech Stack

| Layer | Technology |
|---|---|
| Backend Framework | **Laravel 12** (PHP) |
| Frontend Framework | **Vue.js** (SPA) |
| CSS | **Tailwind CSS 4** |
| Auth/Permissions | **Spatie Permission** (Role + Permission RBAC) |
| Queue | **Laravel Horizon** |
| API Auth | **Laravel Sanctum** |
| Realtime | **Broadcasting (Channels)** |
| Database | MySQL (236 migrations) |
| Exports | **Maatwebsite Excel** |
| Activity Log | **Spatie Activity Log** |
| PDF | Custom `GeneratePDF` |
| Storage | Local / S3 / Wasabi |

---

## 2. Architecture Diagram

```mermaid
graph TD
    A["Browser / Mobile App"] --> B["Vue.js SPA Frontend"]
    B --> C["Laravel API / Routes"]
    C --> D["Middleware: Auth + Permission"]
    D --> E["Controllers / Actions / Services"]
    E --> F["Models (224 Eloquent Models)"]
    F --> G["MySQL Database (236 migrations)"]
    E --> H["Jobs / Queues (Horizon)"]
    E --> I["Notifications / Mail"]
    C --> J["90 Policies (Authorization)"]
    
    K["Spatie Permission"] --> D
    L["permission.json (Roles + ACL)"] --> K
    
    M["Multi-Tenant"] --> N["Team Model"]
    N --> O["Organization Model"]
    N --> F
```

---

## 3. Directory Structure

```
SCHOOL_ERP_SASS/
├── app/
│   ├── Actions/         (183 files) — Business logic actions
│   ├── Casts/           (8)   — Attribute casting
│   ├── Concerns/        (41)  — Reusable traits
│   ├── Console/         (17)  — Artisan commands
│   ├── Enums/           (107) — Enum definitions
│   ├── Events/          (4)   — Event classes
│   ├── Exports/         (4)   — Excel export classes
│   ├── Helpers/         (9)   — Utility helpers  
│   ├── Http/            (1314)— Controllers, Requests, Resources, Middleware
│   ├── Imports/         (35)  — Excel/CSV import classes
│   ├── Jobs/            (70)  — Queue jobs
│   ├── Models/          (224) — Eloquent models
│   ├── Policies/        (90)  — Authorization policies
│   ├── Services/        (696) — Service layer (business logic)
│   └── Support/         (33)  — Helpers, parsers, config builders
├── config/              (25 files) — App configuration
├── database/
│   ├── migrations/      (236) — Database schema
│   ├── seeders/         (10)  — Data seeders
│   └── update/          (10)  — Update scripts
├── resources/
│   ├── var/             — JSON config (permission.json, list.json, etc.)
│   └── views/           — Blade templates
├── routes/
│   ├── modules/         (31 route files) — Feature-based routing
│   └── exports/         (29 export routes)
└── public/              (2046) — Static assets & compiled JS/CSS
```

---

## 4. System Roles (17 Roles)

The system defines **17 roles** in [permission.json](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/resources/var/permission.json). The `admin` role is the super-admin with **unrestricted access** to everything. All other roles have granular permissions.

### Role Hierarchy & Description

| # | Role | Type | Description |
|---|------|------|-------------|
| 1 | **admin** | 🔴 Super Admin | Full unrestricted access. Default user created at setup. Team-independent (`team_id = null`). |
| 2 | **observer** | 👁️ Read-Only | Read-only access across most modules. Can access reports & dashboard stats. Cannot create/edit/delete anything. |
| 3 | **manager** | 🟢 Full Management | Highest operational role. Config access to ALL modules. Full CRUD + export on everything. Can manage users, organization, teams. |
| 4 | **principal** | 🔵 Academic Head | Similar to manager but without config/delete powers. Full academic & student management. Cannot manage system config. |
| 5 | **staff** | 👨‍🏫 Teacher/Staff | Teaching-focused role. Can manage assigned subjects/batches. Create assignments, resources, diary. Mark attendance for assigned classes. Self-service for leaves. |
| 6 | **accountant** | 💰 Finance | Full finance module access — fees, ledgers, transactions, receipts. Can process fee payments. Read access to student/employee records. |
| 7 | **librarian** | 📖 Library | Full library management — books, additions, issue/return. Read access to student/employee records for issuing books. |
| 8 | **exam-incharge** | 📝 Examinations | Manages exam schedules, marks recording, marksheet processing. Can create online exams. Read access to students. |
| 9 | **transport-incharge** | 🚌 Transport | Full transport module — circles, routes, fees, vehicles, trip/fuel/service records. Read access to students/employees. |
| 10 | **inventory-incharge** | 📦 Inventory | Full inventory management — vendors, stock categories, items, purchases, returns, transfers, adjustments, requisitions. |
| 11 | **mess-incharge** | 🍽️ Mess/Canteen | Manages mess menu items, meals, and meal logs. |
| 12 | **hostel-incharge** | 🏠 Hostel | Manages hostel configuration & room allocations. |
| 13 | **attendance-assistant** | ✅ Attendance | Minimal role — login access + todo management. Designed for attendance-taking helpers. |
| 14 | **receptionist** | 🏢 Reception | Manages enquiries, visitor logs, gate passes, call logs, complaints, correspondence. Can create students & guardians. Process fee payments. |
| 15 | **student** | 🎓 Student | Self-access to own profile, fee payments, exam results, assignments, learning materials, diary. Can submit complaints & service requests. |
| 16 | **guardian** | 👨‍👩‍👧 Parent/Guardian | Similar to student — self-access to child's records. Fee payments, complaints, service requests, event viewing. |
| 17 | **user** | 👤 Basic User | Base role with minimal permissions. Used as a default role. |

---

## 5. Role-Permission Matrix (Detailed)

### 5.1 Admin Role
> [!IMPORTANT]
> The **admin** role is the super-admin. It is NOT listed in individual permissions — it has **implicit access to everything** via Spatie Permission's super-admin check.

### 5.2 Manager Role — Full Access Summary

The **manager** has the widest permission set after admin:

| Module | Permissions |
|--------|------------|
| General | Login, Post (config/CRUD/delete), Reports access |
| Dashboard | Stats access |
| Student | Full config, CRUD, export, promotions, fee management, attendance, alumni |
| Guardian | Full CRUD + export |
| Employee | Full CRUD, config, leave management, attendance, payroll, work shifts, timesheets |
| Academic | Sessions, programs, divisions, courses, batches, subjects, timetables, certificates, ID cards |
| Exam | Config, terms, schedules, marks, marksheets, online exams |
| Finance | Config, reports, fee groups/heads/concessions/structures, ledgers, transactions, receipts |
| Calendar | Holidays, events, celebrations |
| Reception | Enquiries, visitor logs, gate passes, complaints, call logs, correspondence |
| Transport | Full transport management |
| Library | Config + full CRUD |
| Inventory | Full inventory management |
| Communication | Config, announcements |
| Resource | Online classes, assignments, lesson plans, syllabus, learning materials, diary, downloads |
| Recruitment | Full job vacancy & application management |
| Gallery | Full CRUD |
| Task | Full CRUD |
| Approval | Types, requests, actions |
| Helpdesk | FAQ + tickets |
| Form | Full CRUD + submissions |
| Activity | Config, trips |

### 5.3 Student Role — Access Summary

| Module | Permissions |
|--------|------------|
| General | Login, password update, posts (read/comment) |
| Student | Self-access to own records only |
| Fee | Make fee payments (including online) |
| Exam | View exam schedules, marksheets, online exams |
| Resource | View assignments, learning materials, diary, book list |
| Calendar | View events |
| Communication | View announcements |
| Reception | Create/edit complaints |
| Gallery | View galleries |
| Form | Submit forms |
| Activity | View trips |
| Todo | Manage personal todos |

### 5.4 Guardian Role — Access Summary

| Module | Permissions |
|--------|------------|
| General | Login, password update, posts (read/comment) |
| Student | Self-access to child's records, dialogue |
| Fee | Make fee payments for child |
| Exam | View exam schedules, marksheets, online exams |
| Resource | View assignments, learning materials, diary, book list |
| Calendar | View events |
| Communication | View announcements |
| Reception | Create/edit complaints |
| Gallery | View galleries |
| Form | Submit forms |
| Activity | View trips |
| Todo | Manage personal todos |

---

## 6. Module Breakdown (31 Modules)

### 🎓 Academic Module
- **Session Management** — Academic year/session CRUD
- **Department** — Academic departments
- **Program/Program Type** — Program management
- **Division** — School divisions/sections
- **Course** — Classes/Grades (e.g., Class 1-12)
- **Batch** — Sections within courses (e.g., Class 10-A)
- **Subject** — Subject management per course/batch
- **Incharge System** — Division/Course/Batch/Subject incharge assignment
- **Class Timing** — Period-wise class timings
- **Timetable** — Weekly timetable allocation
- **Certificate** — Certificate templates & generation
- **ID Card** — Student/Parent/Employee ID card generation
- **Book List** — Academic book lists

### 📝 Exam Module
- **Exam Terms** — Term/semester management
- **Exams** — Exam creation & configuration
- **Grades** — Grading system configuration
- **Assessment** — Assessment types
- **Observation** — Behavioral/observation records
- **Competency** — Competency-based evaluation
- **Exam Schedule** — Date-wise exam scheduling
- **Marks Recording** — Subject/batch-wise marks entry
- **Marksheet** — Marksheet processing & printing
- **Admit Cards** — Exam admit card generation
- **Online Exam** — Online exam with questions/attempts
- **Exam Form** — Exam form management
- **Exam Weightage** — Weightage records

### 👨‍🎓 Student Module
- **Student Management** — Full student lifecycle (admission → alumni)
- **Registration** — Online/offline registration flow with verification
- **Fee Management** — Per-student fee allocation, payment, concessions
- **Attendance** — Daily/subject-wise attendance marking (QR code supported)
- **Promotion** — Batch-to-batch student promotion
- **Transfer** — Transfer certificate management
- **Leave Requests** — Student leave management
- **Service Requests** — Service allocation & requests
- **Edit Requests** — Student/Guardian profile edit request workflow
- **Dialogue** — Communication between institute & student/guardian
- **Tags & Groups** — Student categorization
- **Alumni** — Alumni tracking module
- **Clock In/Out** — Student timesheet management
- **Custom Attendance Types** — Configurable attendance types

### 👨‍👩‍👧 Guardian Module
- **Guardian Management** — CRUD, import, export
- **Link to Students** — Parent-child association

### 👨‍💼 Employee Module
- **Employee Management** — Full employee lifecycle
- **Department & Designation** — Organizational structure
- **Leave Management** — Leave types, allocation, requests, approval
- **Attendance & Work Shifts** — Employee attendance tracking
- **Timesheet** — Import/sync/manage timesheets
- **Payroll** — Salary templates, structures, payroll processing
- **Self-Service** — Employee self-service portal
- **Edit Requests** — Profile edit request workflow
- **Dialogue** — Communication with management
- **Tags & Groups** — Employee categorization
- **Recruitment** — Job vacancies & applications

### 💰 Finance Module
- **Fee Groups & Heads** — Fee structure setup
- **Fee Components** — Configurable fee components
- **Fee Concessions** — Discount/concession management
- **Fee Structures** — Course-batch wise fee structure
- **Fee Payments** — Online/offline fee collection (multiple gateways)
- **Bank Transfer** — Bank transfer payment & approval
- **Ledger Types & Ledgers** — Account ledger management
- **Transactions** — Income/expense transaction tracking
- **Receipts** — Receipt management & printing
- **Day Closure** — Cashier/accountant day closure
- **Day Book** — Financial day book with user-wise collection
- **Reports** — Fee summary, head-wise, course-wise reports

#### Payment Gateways Supported
Razorpay, PayPal, Stripe, Paystack, Billdesk, CCAvenue, Billplz, Hubtel, Amwalpay

### 🚌 Transport Module
- **Transport Circles** — Area/zone management
- **Routes** — Route planning with stoppages
- **Transport Fees** — Transport fee management
- **Stoppages** — Stop point management
- **Vehicles** — Vehicle fleet management
- **Vehicle Incharge** — Driver/incharge assignment
- **Vehicle Documents** — Insurance, permit, RC tracking
- **Trip Records** — Trip logging
- **Fuel Records** — Fuel consumption tracking
- **Service Records** — Vehicle maintenance tracking
- **Case Records** — Accident/incident records
- **Expense Records** — Vehicle expense tracking

### 📖 Library Module
- **Books** — Book catalog management
- **Book Additions** — New book entry/copies
- **Issue & Return** — Book lending workflow
- **Reports** — Library usage reports

### 📦 Inventory Module
- **Vendors** — Supplier management
- **Stock Categories & Items** — Inventory categorization
- **Stock Types** — Item type management
- **Purchases** — Purchase order management
- **Returns** — Return processing
- **Transfers** — Inter-location transfers
- **Adjustments** — Stock adjustments
- **Requisitions** — Stock request management
- **Reports** — Inventory reports

### 🍽️ Mess Module
- **Menu Items** — Food item management
- **Meals** — Meal planning/scheduling
- **Meal Logs** — Daily meal consumption tracking

### 🏠 Hostel Module
- **Hostel Management** — Building/floor/room setup
- **Incharge Assignment** — Hostel incharge management
- **Room Allocation** — Student room allocation

### 🏢 Reception Module
- **Enquiries** — Enquiry management with follow-ups
- **Online Queries** — Web-form based query handling
- **Visitor Logs** — Visitor entry/exit tracking
- **Gate Passes** — Gate pass issuance
- **Complaints** — Complaint registration & resolution
- **Call Logs** — Phone call records
- **Correspondence** — Letter/document correspondence

### 📢 Communication Module
- **Announcements** — School-wide announcements
- **Email** — Email communication
- **SMS** — SMS gateway integration
- **Push Notifications** — Mobile push notifications
- **WhatsApp** — WhatsApp integration
- **Notification System** — In-app notifications

### 📂 Resource Module
- **Online Classes** — Virtual classroom links
- **Assignments** — Homework/assignment management with submission
- **Lesson Plans** — Teacher lesson planning
- **Syllabus** — Syllabus management
- **Learning Materials** — Study material distribution
- **Student Diary** — Daily diary entries
- **Downloads** — Downloadable resources

### 📅 Calendar Module
- **Holidays** — Holiday management
- **Events** — School event management
- **Celebrations** — Birthday/anniversary celebrations

### ✅ Approval Module
- **Approval Types** — Multi-level approval workflow configuration
- **Approval Requests** — Create/review/approve/reject requests

### 📋 Task Module
- **Task Management** — Task creation, assignment, tracking
- **Reminders** — Task reminders with notifications

### 🎫 Helpdesk Module
- **FAQ** — Frequently asked questions management
- **Tickets** — Employee ticket/support system

### 🖼️ Gallery Module
- **Photo Gallery** — Album/image management with watermark support

### 📝 Form Module
- **Custom Forms** — Dynamic form builder
- **Form Submissions** — Submission management

### 🏃 Activity Module
- **Trips** — School trip/excursion management
- **Trip Participants** — Participant management

### 🏗️ Asset Module
- **Building Management** — Campus building/infrastructure

### 📰 Blog Module
- Blog post management (admin-only)

### 📰 News Module
- News article management (admin-only)

### 🌐 Site Module
- **Website Management** — Public school website CMS
- **Pages, Blocks, Events, Gallery** — Website content management

### 💬 Post/Feed Module
- **Wall Posts** — Facebook-style social feed
- **Comments** — Post commenting system

### 😎 Discipline Module
- **Incident Management** — Student discipline incident tracking

### 💼 Recruitment Module
- **Job Vacancies** — Job posting management
- **Job Applications** — Application tracking

---

## 7. Database Overview

**236 migrations** spanning these domains:

| Domain | Key Tables |
|--------|-----------|
| Auth/Users | `users`, `roles`, `permissions`, `role_has_permissions`, `model_has_roles`, `teams`, `organizations` |
| Students | `contacts`, `students`, `guardians`, `student_records`, `registrations`, `qualifications`, `documents` |
| Employees | `employees`, `departments`, `designations`, `work_shifts`, `timesheets` |
| Academic | `periods`, `divisions`, `courses`, `batches`, `subjects`, `timetables`, `class_timings`, `certificates` |
| Exam | `exams`, `exam_terms`, `exam_schedules`, `exam_marks`, `exam_grades`, `online_exams` |
| Finance | `fee_groups`, `fee_heads`, `fee_structures`, `fee_concessions`, `transactions`, `receipts`, `ledgers` |
| Transport | `transport_circles`, `transport_routes`, `vehicles`, `stoppages`, `vehicle_documents` |
| Library | `books`, `book_additions`, `book_issues` |
| Inventory | `stock_categories`, `stock_items`, `stock_purchases`, `vendors` |
| Communication | `announcements`, `posts`, `comments`, `galleries` |
| Misc | `todos`, `reminders`, `activities`, `custom_fields`, `tags`, `media` |

---

## 8. Key Configuration Files

| File | Purpose |
|------|---------|
| [permission.json](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/resources/var/permission.json) | All 17 roles & 300+ permission definitions |
| [config/permission.php](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/config/permission.php) | Spatie Permission config |
| [config/app.php](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/config/app.php) | Laravel app config |
| [.env](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/.env) | Environment variables |
| [DatabaseSeeder.php](file:///d:/PROJECTS/YASHU_MITTAL/SCHOOL_ERP_SASS/database/seeders/DatabaseSeeder.php) | Initial setup — creates admin team, roles, admin user |

---

## 9. Multi-Tenant Architecture

```mermaid
graph LR
    A["Organization"] --> B["Team 1 (School Branch A)"]
    A --> C["Team 2 (School Branch B)"]
    B --> D["Roles scoped to Team 1"]
    C --> E["Roles scoped to Team 2"]
    D --> F["Users in Team 1"]
    E --> G["Users in Team 2"]
    H["Admin Role"] --> I["team_id = NULL (Global)"]
```

- **Organization** = Parent entity (e.g., an education trust)
- **Team** = Individual school branch
- Roles are **team-scoped** — each team gets its own role instances
- Only `admin` has `team_id = NULL` (global access)
- Users have a `current_team_id` to switch between branches
- `UserScope` enum defines access levels: `ALL_TEAMS`, `ORGANIZATION_WISE`, `MULTIPLE_TEAMS`, `CURRENT_TEAM`

---

## 10. Authentication & Authorization Flow

```mermaid
sequenceDiagram
    actor User
    participant Auth as Laravel Auth
    participant Middleware as Permission Middleware
    participant Policy as 90 Policies
    participant Controller as Controller/Action
    
    User->>Auth: Login (Email/Username/OTP)
    Auth->>Auth: Check UserStatus (Activated/Banned/Pending)
    Auth-->>User: Sanctum Token
    User->>Middleware: API Request + Token
    Middleware->>Middleware: Check Permission (Spatie)
    Middleware->>Policy: Authorize Action
    Policy-->>Controller: Allow/Deny
    Controller-->>User: Response
```

- Login with **Email**, **Username**, **SMS OTP**, or **Social Login**
- User statuses: `ACTIVATED`, `BANNED`, `DISAPPROVED`, `PENDING_VERIFICATION`, `PENDING_APPROVAL`
- API protected by **Laravel Sanctum**
- IP whitelist/blacklist support
- Failed login attempt tracking
- Force password change feature

---

## 11. Default Admin Credentials

| Field | Value |
|-------|-------|
| Username | `admin` |
| Email | `admin@admin.com` |
| Password | `password` |

> [!CAUTION]
> Change these credentials immediately after first login!
