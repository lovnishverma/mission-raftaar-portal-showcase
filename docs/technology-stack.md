# Technology Stack & High-Level Architecture

[← Back to Main README](../README.md)

---

## Confidentiality Notice

To safeguard institutional security and proprietary intellectual property, this document intentionally excludes server credentials, internal endpoints, database table/column schemas, environment variables, deployment secrets, and private infrastructure topologies. All technical details below describe confirmed architectural patterns, languages, and client/server capabilities at a portfolio-safe level.

---

## Confirmed Technology Stack

Mission RAFTAAR was engineered with a **zero-framework, zero-build-step architecture** so the platform achieves sub-second response times and runs reliably across institutional Linux VPS servers, Apache/Nginx deployments, and standard PHP hosting without Composer or Node toolchain lock-in.

| Layer | Confirmed Technology | Architectural Role |
| :--- | :--- | :--- |
| **Backend Runtime** | **PHP 8.0+** (Procedural + Modular Core) | 220+ modular PHP scripts (`73,890+ LOC`) organized cleanly by domain and stakeholder tier |
| **Relational Database** | **MySQL 5.7+ / MariaDB** via **PDO** | 60+ normalized relational entities with strict prepared statements throughout |
| **Markup & Layout** | **HTML5**, Semantic Templates | Shared header/footer layout engine with dynamic SEO & OpenGraph metadata |
| **Styling & Design System** | **Custom Vanilla CSS3** (`6,600+ LOC`) | CSS Custom Properties, Dark Mode theme switching, Responsive Grid/Flexbox, Print Gazette stylesheets |
| **Client Interactivity** | **Vanilla ES6+ JavaScript** (`980+ LOC`) | Real-time judging auto-polling, TV Kiosk auto-cycle, rubric totals, client-side filtering, exam proctoring |
| **Progressive Web App (PWA)** | **Web App Manifest + Service Worker** | Offline resilience, installable mobile experience across low-bandwidth school networks |
| **Data Visualization & Rich UI** | **Chart.js**, **Quill.js**, **Fancybox**, **Canvas Confetti**, **Font Awesome** | Analytics dashboards, rich lesson authoring, media lightboxes, achievement celebrations |
| **Packaging & Reporting** | **PHP ZipArchive** & **UTF-8 CSV/Gazette Streams** | Portable `.zip` course backup/restore & instant Excel-compatible District/State Gazettes |
| **Automated Email (`Auto-Mails`)** | **Transactional Email Dispatch Layer** *(SMTP / Mailer — `[Placeholder: confirm exact library if desired]`)* | Event-driven automated notifications for onboarding, portal updates, and stakeholder alerts *(configs/secrets excluded)* |
| **Security Architecture** | **PDO Prepared Statements**, **CSRF Tokens**, **HTTP-Only Sessions**, **RBAC** | Strict SQLi/CSRF prevention, parameterized queries, and role-guard middleware |

---

## High-Level Conceptual Architecture

The application separates public programme interfaces, role-authenticated portals, real-time evaluation workflows, and core shared services:

```mermaid
flowchart TB
    subgraph Stakeholders["Stakeholder Presentation Layer"]
        PUB["Public Visitors & Certificate Verifiers"]
        STU["Students (Courses, Quizzes, Tech Fair)"]
        TCH["Teachers (Batches, Gradebooks, Travel Claims)"]
        JDG["Evaluators / Judges (Live Rubric Scoring)"]
        DNO["District Nodal Officers (23 Districts)"]
        ADM["State & Local Admins (Governance & Analytics)"]
    end

    subgraph App["Mission RAFTAAR Application Layer (Vanilla PHP 8 + JS/CSS)"]
        AUTH["Auth, RBAC Guards & CSRF Layer"]
        LMS["LMS Engine, Proctor & Gamification"]
        FAIR["Digital Innovation Fair & Live Judging Engine"]
        COMM["Forums, Blogs, Mentoring & Helpdesk"]
        MAIL["Automated Email & Notification Engine"]
        EXP["ZIP Course Packager & CSV Gazette Exporter"]
    end

    subgraph Data["Persistence & Asset Layer (Private)"]
        DB[("MySQL / MariaDB via PDO<br/>(100% Prepared Statements)")]
        MEDIA["Sanitized Media & Document Storage"]
    end

    PUB --> AUTH
    STU --> AUTH
    TCH --> AUTH
    JDG --> AUTH
    DNO --> AUTH
    ADM --> AUTH

    AUTH --> LMS
    AUTH --> FAIR
    AUTH --> COMM
    AUTH --> MAIL
    AUTH --> EXP

    LMS --> DB
    FAIR --> DB
    COMM --> DB
    EXP --> MEDIA
```

---

## Core Engineering Principles

1. **Zero-Dependency Maintainability:**
   - Avoids heavy PHP/JS framework churn so institutional teams can deploy patches instantly without `node_modules` or Composer dependency drift.
2. **Performance at Statewide Scale:**
   - Designed for large institutional cohorts (tens of thousands of educator/student accounts) using index-friendly SQL queries, $O(1)$ PHP associative hydration maps to eliminate $N+1$ query loops, and lightweight filesystem stats caching for public traffic spikes.
3. **Human-in-the-Loop Governance:**
   - Automated systems compute live rubric averages and deterministic tie-breakers, while **official winners and State Qualifiers require explicit authorization** by the District Nodal Officer or Administrator—never autodeclared prematurely.
4. **Defense-in-Depth Security:**
   - 100% parameterized PDO database calls, session cookie hardening, uniform CSRF field verification on every POST action, file-upload sanitization, and role-sandboxed views (including an isolated Lesson Preview Mode so administrators never pollute live student gamification leaderboards).
