<div align="center">

# 🚀 HackNexus '26 — Campus Hackathon Website & Project Plan

**A sleek, minimalist 36-hour hackathon website and Software Project Management blueprint built with tonal depth, plain-English copy, custom SVG visuals, and instant digital entry passes.**

[![Project Status](https://img.shields.io/badge/Status-Frontend%20Implemented-0F9D58?style=for-the-badge)](#)
[![Team Project](https://img.shields.io/badge/Course-Software%20Project%20Management-E8501A?style=for-the-badge)](#)
[![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JavaScript-111113?style=for-the-badge)](#)
[![Database](https://img.shields.io/badge/Planned%20DB-PostgreSQL%20%2F%20MySQL-6E6E73?style=for-the-badge)](#)

[Overview](#-project-overview) •
[Implemented Features](#-implemented-website-features) •
[Project Plan](#-project-plan--work-breakdown-structure) •
[Activities](#-project-activities) •
[File Structure](#-repository-file-structure) •
[Database Schema](#-database-schema) •
[Team Roles](#-team-roles--responsibilities) •
[Getting Started](#-getting-started)

</div>

---

## 📌 Project Overview

**HackNexus '26** is a team-planned and engineered web portal for our flagship **36-hour campus hackathon** (`Feb 20–21, 2027`). The goal of this project is two-fold:
1. **Deliver an Apple / Linear / Notion-inspired frontend** (`index.html` + `style.css`) using borderless tonal depth (`#F5F5F7` canvas + `#FFFFFF` surfaces), a single solid accent (`#E8501A`), `DM Sans` + `Inter` typography, and `30ms` snappy micro-interactions with blur-on-scroll reveals.
2. **Provide a complete Software Project Management (SPM) blueprint**—including Work Breakdown Structure (WBS), team roles, development activities, scalable folder architecture, and a normalized relational database schema—for scaling the platform with a backend API and persistent SQL database.

---

## ✨ Implemented Website Features

The live frontend in [`index.html`](index.html) and [`style.css`](style.css) currently includes:

- **Frosted Sticky Navbar:** Minimalist translucent header (`backdrop-filter: saturate(180%) blur(20px)`) with track/schedule/prize/FAQ links, pass counter badge, and mobile drawer.
- **Editorial Hero & Custom SVG Visual:** Clean hierarchy with live countdown (`Days / Hours / Mins / Secs`) to **Feb 20, 2027** and custom architectural SVG illustration.
- **Why Join Pillars:** Three borderless editorial pillars with custom stroke icons explaining the hackathon in plain English.
- **Interactive Track Switcher:** Four hackathon tracks (*AI & Everyday Tools*, *FinTech & Campus Life*, *Climate & Hardware*, *Open Innovation*) with custom SVG visuals and smooth blur transitions.
- **36-Hour Weekend Schedule:** Segmented Saturday/Sunday toggle with clean unboxed timeline rows.
- **Prizes Bento & Mentors:** Asymmetric white surfaces highlighting the `₹1,00,000` Grand Winner, `₹50,000` Runner-Up, `₹25,000` Track Awards, and industry mentors.
- **Zero-Paperwork Registration & Pass Wallet:** Solo/team registration form with instant `HN26-XXXXX` digital passes persisted in `localStorage`.
- **Blur Scroll Animations & 30ms Feedback:** GPU-accelerated `blur(8px) -> blur(0)` `IntersectionObserver` scroll reveals, `30ms` button/tab transitions, and `prefers-reduced-motion` support.

---

## 🗺️ Project Plan & Work Breakdown Structure

### Project Lifecycle Flow

```mermaid
flowchart LR
    P1["1. Initiation<br/>& Scope"] --> P2["2. Planning<br/>& UI/DB Design"]
    P2 --> P3["3. Frontend Build<br/>(index.html & style.css)"]
    P2 --> P4["4. Backend & DB<br/>Implementation"]
    P3 --> P5["5. Integration,<br/>Testing & QA"]
    P4 --> P5
    P5 --> P6["6. Deployment &<br/>Fest Operations"]
```

### Phase-by-Phase Task Breakdown

#### Phase 1: Initiation & Requirement Gathering (Week 1)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T1.1** | Stakeholder Interviews | Gather event rules, fees, and capacities from club heads & faculty. | Requirement Notes | ✅ Done |
| **T1.2** | Scope & SRS Definition | Define functional & non-functional requirements and user roles. | Project Scope | ✅ Done |
| **T1.3** | Tech Stack Finalization | Select HTML5/CSS3/JS frontend + Node.js/Express & SQL backend plan. | Architecture Plan | ✅ Done |
| **T1.4** | Git Repository Setup | Initialize repo, branching conventions, and documentation baseline. | Git Repo + `README.md` | ✅ Done |

#### Phase 2: Planning & System Design (Week 2)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T2.1** | UI/UX Wireframing | Design borderless Apple/Linear-inspired layout, tonal depth, and custom SVGs. | Layout Blueprint | ✅ Done |
| **T2.2** | Design System Tokens | Define CSS tokens (`#F5F5F7` canvas, `#FFFFFF` surface, `#E8501A` accent, `DM Sans`). | `style.css` `:root` | ✅ Done |
| **T2.3** | Database Modeling | Design normalized ER diagram and SQL DDL schema for all 9 entities. | SQL Schema & ERD | ✅ Done |
| **T2.4** | API Contract Design | Define REST routes for auth, events, teams, registrations, and payments. | Endpoint Spec | 🟡 Planned |

#### Phase 3: Frontend Development (Weeks 3–4)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T3.1** | Hero & Custom Visuals | Build hero section, live countdown strip, and geometric SVG illustration. | `index.html` + `style.css` | ✅ Done |
| **T3.2** | Interactive Track Switcher | Build 4 problem tracks with custom SVG graphics and blur-switch animation. | `index.html` + `style.css` | ✅ Done |
| **T3.3** | Weekend Schedule & Prizes | Build Saturday/Sunday segmented timeline and prizes/mentors bento grid. | `index.html` + `style.css` | ✅ Done |
| **T3.4** | Registration & Pass Wallet | Build solo/team form validation and `localStorage` pass wallet (`HN26-*`). | `index.html` + `style.css` | ✅ Done |
| **T3.5** | Motion & FAQ Accordion | Implement `30ms` micro-interactions, blur scroll reveals, and FAQ accordion. | `index.html` + `style.css` | ✅ Done |

#### Phase 4: Backend & Database Implementation (Weeks 4–5)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T4.1** | Express Server & DB Pool | Configure Node/Express API server and PostgreSQL/MySQL connection. | `backend/src/server.js` | 🟡 Planned |
| **T4.2** | Authentication & RBAC | Implement JWT login/signup, password hashing, and coordinator/admin roles. | `authController.js` | 🟡 Planned |
| **T4.3** | Registration & Team APIs | Persist registrations, invite codes, capacity caps, and QR tokens in SQL. | `registrationController.js` | 🟡 Planned |
| **T4.4** | Payment & Email Alerts | Verify UPI/card payment webhooks and send confirmation emails with QR pass. | `emailService.js` | 🟡 Planned |

#### Phase 5: Integration, Testing & QA (Week 6)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T5.1** | Frontend-to-API Wiring | Replace local mock state with live `fetch()` calls to backend endpoints. | Integrated Web App | 🟡 Planned |
| **T5.2** | Responsive & Cross-Browser QA | Test desktop, tablet, and mobile breakpoints across Chrome, Edge, Safari. | QA Sign-off | 🟡 Planned |
| **T5.3** | Edge-Case & Load Testing | Test full-capacity events, duplicate team names, and registration spikes. | Test Report | 🟡 Planned |

#### Phase 6: Deployment & Live Fest Operations (Week 7+)
| ID | Task | Description | Deliverable | Status |
| :--- | :--- | :--- | :--- | :--- |
| **T6.1** | Production Hosting & SSL | Deploy static frontend and backend API with HTTPS and daily DB backups. | Live URL | 🟡 Planned |
| **T6.2** | Coordinator Check-in Prep | Train student volunteers to scan QR tokens and export participant CSVs. | Operations Guide | 🟡 Planned |
| **T6.3** | Post-Fest Wrap-up | Publish winners, issue e-certificates, and archive fest metrics. | Final SPM Report | 🟡 Planned |

---

## ⚙️ Project Activities

To manage the project smoothly from ideation to fest day, our team executes five core activity tracks:

<details open>
<summary><strong>1. Project Management & Agile Coordination</strong></summary>

- **Sprint Planning & Standups:** Weekly milestone check-ins to assign WBS tasks, review blockers, and adjust timelines before registration deadlines.
- **Issue & Board Tracking:** Track features and bugs (`P0-critical`, `frontend`, `backend`, `database`) using GitHub Issues and Projects.
- **Branch Protection & Code Reviews:** Develop features in isolated `feature/*` branches and require peer review before merging into `dev` or `main`.
- **Risk Mitigation:** Prepare fallback plans for peak registration traffic, payment gateway timeouts, and last-minute room/venue reallocations.

</details>

<details open>
<summary><strong>2. UI/UX Design & Content Curation</strong></summary>

- **Minimalist Design System:** Maintain borderless tonal depth (`#F5F5F7` canvas, `#FFFFFF` surfaces, single `#E8501A` accent) paired with `DM Sans` and `Inter` typography.
- **Plain-English Senior Copywriting:** Keep copy concise, approachable, and free of unnecessary text density or numeric indexes.
- **Motion & Accessibility:** Pair `30ms` tactile hover states with smooth `blur(8px) -> blur(0)` scroll reveals and `@media (prefers-reduced-motion: reduce)` fallbacks.

</details>

<details open>
<summary><strong>3. Software Engineering & Security</strong></summary>

- **Modular Frontend Logic:** Keep markup semantic in `index.html`, styling organized by section in `style.css`, and state transitions clean.
- **Server-Side Validation (Planned Backend):** Enforce seat capacities, unique `(user_id, event_id)` constraints, JWT authentication, and input sanitization.
- **Digital Pass Generation:** Issue unique pass tokens (`HN26-XXXXX`) for fast gate and hall check-ins.

</details>

<details open>
<summary><strong>4. Testing & Quality Assurance</strong></summary>

- **Form & Rule Validation:** Verify required fields, email formats, solo vs. team rule enforcement, and error messaging.
- **UI & Accessibility Checks:** Verify keyboard focus states, ARIA attributes (`aria-expanded`, `role="dialog"`), contrast ratios, and mobile drawers.
- **Dry-Run UAT:** Run simulated registrations with coordinators before public launch.

</details>

<details open>
<summary><strong>5. Event-Day & Post-Fest Operations</strong></summary>

- **Live Venue Check-In:** Verify participant passes at registration desks and update live announcements on schedule shifts.
- **Attendance & Result Publishing:** Record check-in timestamps, announce round qualifiers, and distribute participation certificates.

</details>

---

## 📁 Repository File Structure

### Current Repository Files
```text
College-techfest-Website/
├── index.html          # Minimalist hackathon site (Hero, Tracks, Schedule, Prizes, Register, Passes, FAQ)
├── style.css           # Borderless tonal depth (#F5F5F7 / #FFFFFF), #E8501A accent & 30ms/blur motion CSS
└── README.md           # Project plan, tasks, activities, file architecture & SQL database schema
```

### Target Full-Stack Architecture (Planned Expansion)
```text
College-techfest-Website/
├── index.html                      # Entry landing page (implemented)
├── style.css                       # Main stylesheet (implemented)
├── README.md                       # Project documentation (implemented)
│
├── assets/                         # Static media (planned)
│   ├── images/                     # Event posters, speaker photos, sponsor logos
│   └── docs/                       # Downloadable PDF rulebooks
│
├── backend/                        # REST API Server - Node.js + Express (planned)
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── server.js               # App entry point & middleware setup
│       ├── config/db.js            # PostgreSQL / MySQL connection pool
│       ├── middleware/
│       │   └── authMiddleware.js   # JWT verification & role-based access control
│       ├── controllers/
│       │   ├── authController.js
│       │   ├── eventController.js
│       │   ├── registrationController.js
│       │   └── paymentController.js
│       ├── routes/
│       │   ├── authRoutes.js
│       │   ├── eventRoutes.js
│       │   └── registrationRoutes.js
│       └── utils/
│           ├── qrGenerator.js      # Signed QR token generation
│           └── emailService.js     # Automated registration confirmation emails
│
├── database/                       # Database scripts (planned)
│   ├── schema.sql                  # Relational DDL schema
│   └── seed.sql                    # Sample events, schedule slots & admin user
│
└── docs/                           # SPM & Engineering docs (planned)
    ├── SRS.md                      # Software Requirements Specification
    ├── api-spec.md                 # REST API reference
    └── testing-checklist.md        # QA & UAT test scenarios
```

---

## 🗄️ Database Schema

To transition the frontend registration system into a multi-user production platform, the backend uses a **normalized relational database (PostgreSQL / MySQL)**.

### Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o{ REGISTRATIONS : "submits"
    USERS ||--o{ TEAMS : "leads"
    USERS ||--o{ TEAM_MEMBERS : "joins"
    USERS ||--o{ ANNOUNCEMENTS : "publishes"
    EVENTS ||--o{ REGISTRATIONS : "receives"
    EVENTS ||--o{ TEAMS : "hosts"
    EVENTS ||--o{ SCHEDULE : "has_slots"
    TEAMS ||--o{ TEAM_MEMBERS : "contains"
    TEAMS ||--o| REGISTRATIONS : "linked_to"
    REGISTRATIONS ||--o| PAYMENTS : "settled_by"

    USERS {
        int user_id PK
        varchar full_name
        varchar email UK
        varchar phone
        varchar college_name
        varchar password_hash
        enum role "student | coordinator | admin"
        timestamp created_at
    }

    EVENTS {
        int event_id PK
        varchar title
        varchar slug UK
        text description
        enum category "technical | robotics | workshop | gaming"
        int min_team_size
        int max_team_size
        decimal registration_fee
        int max_participants
        varchar venue
        timestamp event_start
        int coordinator_id FK
        boolean is_active
    }

    TEAMS {
        int team_id PK
        int event_id FK
        int leader_id FK
        varchar team_name
        varchar invite_code UK
        timestamp created_at
    }

    TEAM_MEMBERS {
        int member_id PK
        int team_id FK
        int user_id FK
        enum status "invited | joined"
        timestamp joined_at
    }

    REGISTRATIONS {
        int registration_id PK
        int user_id FK
        int event_id FK
        int team_id FK
        varchar qr_token UK
        enum status "pending | confirmed | cancelled"
        boolean checked_in
        timestamp checked_in_at
        timestamp registered_at
    }

    PAYMENTS {
        int payment_id PK
        int registration_id FK
        decimal amount
        varchar transaction_ref UK
        enum payment_method "upi | card | netbanking | free"
        enum status "initiated | success | failed | refunded"
        timestamp paid_at
    }

    SCHEDULE {
        int schedule_id PK
        int event_id FK
        int day_number
        varchar round_name
        varchar venue
        timestamp start_time
        timestamp end_time
    }

    ANNOUNCEMENTS {
        int announcement_id PK
        varchar title
        text message
        enum priority "normal | urgent"
        int created_by FK
        timestamp created_at
    }

    SPONSORS {
        int sponsor_id PK
        varchar name
        enum tier "title | gold | silver | partner"
        varchar logo_url
        varchar website_url
    }
```

### Tables Summary

| Table | Purpose | Key Constraints |
| :--- | :--- | :--- |
| **`users`** | Stores students, coordinators, and admins. | `email` UNIQUE, role check constraint. |
| **`events`** | Stores event details, pricing, team limits, and venues. | `slug` UNIQUE, `coordinator_id` FK -> `users`. |
| **`teams`** | Manages team names and invite codes per event. | `invite_code` UNIQUE, `(event_id, team_name)` UNIQUE. |
| **`team_members`** | Maps students into teams. | `(team_id, user_id)` UNIQUE. |
| **`registrations`** | Tracks participant entries, `qr_token`, and check-in state. | `qr_token` UNIQUE, `(user_id, event_id)` UNIQUE. |
| **`payments`** | Records payment references and settlement status. | `registration_id` UNIQUE FK -> `registrations`. |
| **`schedule`** | Stores multi-day fest slots and room allocations. | `event_id` FK -> `events`. |
| **`announcements`** | Powers the live announcement bar on the site. | `created_by` FK -> `users`. |
| **`sponsors`** | Stores sponsor tiers, logos, and external URLs. | Standalone showcase table. |

<details>
<summary><strong>📄 Click to view complete, SQL DDL Script (<code>database/schema.sql</code>)</strong></summary>

```sql
CREATE TABLE users (
    user_id        SERIAL PRIMARY KEY,
    full_name      VARCHAR(100) NOT NULL,
    email          VARCHAR(150) UNIQUE NOT NULL,
    phone          VARCHAR(20) NOT NULL,
    college_name   VARCHAR(150) NOT NULL,
    password_hash  VARCHAR(255) NOT NULL,
    role           VARCHAR(20) NOT NULL DEFAULT 'student'
                   CHECK (role IN ('student', 'coordinator', 'admin')),
    created_at     TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE events (
    event_id          SERIAL PRIMARY KEY,
    title             VARCHAR(120) NOT NULL,
    slug              VARCHAR(140) UNIQUE NOT NULL,
    description       TEXT NOT NULL,
    category          VARCHAR(30) NOT NULL
                      CHECK (category IN ('technical', 'robotics', 'workshop', 'gaming')),
    min_team_size     INT NOT NULL DEFAULT 1,
    max_team_size     INT NOT NULL DEFAULT 1,
    registration_fee  DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    max_participants  INT NOT NULL,
    venue             VARCHAR(120) NOT NULL,
    event_start       TIMESTAMP NOT NULL,
    coordinator_id    INT REFERENCES users(user_id) ON DELETE SET NULL,
    is_active         BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE teams (
    team_id      SERIAL PRIMARY KEY,
    event_id     INT NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    leader_id    INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    team_name    VARCHAR(100) NOT NULL,
    invite_code  VARCHAR(16) UNIQUE NOT NULL,
    created_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (event_id, team_name)
);

CREATE TABLE team_members (
    member_id  SERIAL PRIMARY KEY,
    team_id    INT NOT NULL REFERENCES teams(team_id) ON DELETE CASCADE,
    user_id    INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    status     VARCHAR(20) NOT NULL DEFAULT 'joined'
               CHECK (status IN ('invited', 'joined')),
    joined_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (team_id, user_id)
);

CREATE TABLE registrations (
    registration_id  SERIAL PRIMARY KEY,
    user_id          INT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    event_id         INT NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    team_id          INT REFERENCES teams(team_id) ON DELETE SET NULL,
    qr_token         VARCHAR(64) UNIQUE NOT NULL,
    status           VARCHAR(20) NOT NULL DEFAULT 'pending'
                     CHECK (status IN ('pending', 'confirmed', 'cancelled')),
    checked_in       BOOLEAN NOT NULL DEFAULT FALSE,
    checked_in_at    TIMESTAMP,
    registered_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (user_id, event_id)
);

CREATE TABLE payments (
    payment_id       SERIAL PRIMARY KEY,
    registration_id  INT UNIQUE NOT NULL REFERENCES registrations(registration_id) ON DELETE CASCADE,
    amount           DECIMAL(10, 2) NOT NULL,
    transaction_ref  VARCHAR(100) UNIQUE NOT NULL,
    payment_method   VARCHAR(20) NOT NULL
                     CHECK (payment_method IN ('upi', 'card', 'netbanking', 'free')),
    status           VARCHAR(20) NOT NULL DEFAULT 'initiated'
                     CHECK (status IN ('initiated', 'success', 'failed', 'refunded')),
    paid_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE schedule (
    schedule_id  SERIAL PRIMARY KEY,
    event_id     INT NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    day_number   INT NOT NULL CHECK (day_number >= 1),
    round_name   VARCHAR(100) NOT NULL,
    venue        VARCHAR(120) NOT NULL,
    start_time   TIMESTAMP NOT NULL,
    end_time     TIMESTAMP NOT NULL
);

CREATE TABLE announcements (
    announcement_id  SERIAL PRIMARY KEY,
    title            VARCHAR(150) NOT NULL,
    message          TEXT NOT NULL,
    priority         VARCHAR(15) NOT NULL DEFAULT 'normal'
                     CHECK (priority IN ('normal', 'urgent')),
    created_by       INT REFERENCES users(user_id) ON DELETE SET NULL,
    created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE sponsors (
    sponsor_id   SERIAL PRIMARY KEY,
    name         VARCHAR(100) NOT NULL,
    tier         VARCHAR(20) NOT NULL
                 CHECK (tier IN ('title', 'gold', 'silver', 'partner')),
    logo_url     VARCHAR(255) NOT NULL,
    website_url  VARCHAR(255)
);
```

</details>

---

## 👥 Team Roles & Responsibilities

| Role | Responsibilities | Deliverables |
| :--- | :--- | :--- |
| **Project Manager / Lead** | Sprint planning, WBS tracking, risk mitigation, PR reviews. | Project Plan, Milestones |
| **UI/UX Designer** | Color tokens, responsive layouts, modal UX, event assets. | Design System, `style.css` |
| **Frontend Developer(s)** | Semantic HTML, interactive filters, schedule tabs, pass wallet. | `index.html`, JS Modules |
| **Backend Developer(s)** | REST API endpoints, JWT auth, team & payment logic. | `backend/src/` (Planned) |
| **Database & DevOps** | SQL schema design, migrations, hosting, backups. | `database/schema.sql` (Planned) |
| **QA & Content Lead** | Cross-browser testing, event rulebooks, live fest alerts. | QA Checklist, Event Copy |

---

## 🚀 Getting Started

### Run the Current Website Locally
Since the frontend uses zero build dependencies, you can run it immediately:

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/College-techfest-Website.git
cd College-techfest-Website

# 2. Open index.html directly in your browser, or start a local static server:
npx serve .
```

### Planned Git Branching Workflow
- `main` — Production-ready release branch
- `dev` — Integration branch for tested features
- `feature/<name>` — Feature branches (e.g., `feature/backend-api`)

---

<div align="center">

Built for **Software Project Management (SPM)** • **HackNexus '26 Team**

</div>
