<div align="center">

![Mission RAFTAAR Official Portal Showcase Banner](assets/portfolio-banner.jpg)

# 🚀 Mission RAFTAAR — Statewide EdTech, LMS & Innovation Portal

**Flagship Educational Technology Initiative of the Department of School Education, Government of Punjab**  
*Implemented by **NIELIT Ropar** (National Institute of Electronics & Information Technology)*

[![Official Portal](https://img.shields.io/badge/Live%20Portal-missionraftaar.org-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://missionraftaar.org/)
[![Role](https://img.shields.io/badge/Role-Lead%20Developer%20%26%20Project%20Engineer-0F766E?style=for-the-badge)](docs/my-contribution.md)
[![Stack](https://img.shields.io/badge/Stack-PHP%208%20%E2%80%A2%20MySQL%20PDO%20%E2%80%A2%20PWA-7C3AED?style=for-the-badge)](docs/technology-stack.md)
[![Codebase Scale](https://img.shields.io/badge/Scale-81%2C800%2B%20LOC%20%E2%80%A2%20236%2B%20Files-1E293B?style=for-the-badge)](docs/architecture-case-study.md)
[![Architecture](https://img.shields.io/badge/Framework-Zero--Dependency%20Custom%20Engine-059669?style=for-the-badge)](docs/technology-stack.md)
[![License: MIT (Docs)](https://img.shields.io/badge/Docs%20License-MIT-16A34A?style=for-the-badge)](LICENSE)

> **Public Engineering Portfolio Showcase (Documentation Only)**  
> This repository showcases the **system architecture, engineering scale, platform capabilities, and verified technical case studies** I led as **Project Engineer & Lead Developer** at **NIELIT Ropar** for the **Mission RAFTAAR** web portal.  
> **All proprietary source code, database schemas, credentials, and institutional data are strictly excluded** to honor intellectual property and government confidentiality.

[🌐 Visit Live Portal](https://missionraftaar.org/) · [📖 Project Overview](docs/project-overview.md) · [👨‍💻 My Contribution](docs/my-contribution.md) · [⚙️ Platform Features](docs/platform-features.md) · [🛠️ Tech Stack](docs/technology-stack.md) · [🧠 Case Studies](docs/architecture-case-study.md)

</div>

---

## 📑 Table of Contents

- [Executive Overview](#-executive-overview)
- [Engineering Scale & Platform Snapshot](#-engineering-scale--platform-snapshot)
- [Platform Architecture & Subsystems](#-platform-architecture--subsystems)
- [My Role & Engineering Highlights](#-my-role--engineering-highlights)
- [Confirmed Technology Stack](#-confirmed-technology-stack)
- [Public UI Screenshots](#-public-ui-screenshots)
- [Programme Impact Across Punjab](#-programme-impact-across-punjab)
- [Repository Structure](#-repository-structure)
- [Confidentiality & Intellectual Property](#-confidentiality--intellectual-property)
- [Project Leadership & Acknowledgements](#-project-leadership--acknowledgements)

---

## 🎯 Executive Overview

**Mission RAFTAAR** (*Robotics and AI Framework for Teachers Advancement and Academia Readiness*) is a flagship statewide educational technology programme of the **Department of School Education, Government of Punjab**, implemented by **NIELIT Ropar**.

I served as **Project Engineer & Lead Developer** at **NIELIT Ropar**, leading the architecture and delivery of [missionraftaar.org](https://missionraftaar.org/)—a large-scale, full-stack institutional portal uniting a **statewide Learning Management System (LMS)**, **6-tier role governance**, **bilingual English/Punjabi UI**, **proctored assessments**, **gamified analytics**, and a **real-time 23-district Digital Innovation Fair (Tech Fair) live judging platform**.

| Institutional Attribute | Details |
| :--- | :--- |
| **Initiative Authority** | Department of School Education, Government of Punjab *(Flagship Initiative)* |
| **Implementation Partner** | NIELIT Ropar (National Institute of Electronics & Information Technology, Rupnagar) |
| **Live Production Portal** | [https://missionraftaar.org/](https://missionraftaar.org/) |
| **My Designation & Role** | Project Engineer & Lead Developer |
| **Core Mandate** | Architecting & delivering Punjab's AI, Robotics, IoT, and Cyber Safety LMS & Innovation Platform |

---

## 📊 Engineering Scale & Platform Snapshot

Engineered completely in **Zero-Dependency Vanilla PHP 8 + MySQL (PDO) + Vanilla CSS3/ES6+** to guarantee rock-solid stability, instant deployment without Composer/Webpack build drift, and high throughput across institutional infrastructure:

| Metric | Verified Scope | Notes |
| :--- | :--- | :--- |
| **Total Source Code** | **81,800+ Lines of Code** | `73,890+` lines PHP + `6,620+` CSS + `980+` JS + HTML |
| **Modular Codebase** | **236+ Source Files** | `221` modular PHP scripts organized across stakeholder domains |
| **Relational Persistence** | **60+ Normalized Entities** | 100% PDO prepared statements with index-tuned queries |
| **Role Architecture** | **6+ Institutional Stakeholder Tiers** | State Admin, Local Admin, DNO (`23` Districts), Judge, Teacher (`2` Tiers), Student |
| **Statewide Reach** | **425 Government Schools** | `356` PM SHRI Schools + `69` GSSS across **all 23 Punjab districts** |
| **State Fair Qualification** | **23 Districts → 69 State Qualifiers** | Multi-judge live rubric scoring & DNO-governed podium declaration |

---

## ⚙️ Platform Architecture & Subsystems

```mermaid
flowchart TB
    subgraph Users["Multi-Tier Stakeholder Access"]
        PUB["Public & Certificate Verifiers"]
        STU["UDISE-Mapped Students"]
        TCH["Teachers (Computer & Volunteer Tiers)"]
        JDG["Technical Judges & Evaluators"]
        DNO["District Nodal Officers (23 Districts)"]
        ADM["State & Local Admins"]
    end

    subgraph Core["Mission RAFTAAR Custom Engine (PHP 8 + PDO + Vanilla JS/CSS)"]
        SEC["RBAC Guards • 100% PDO • CSRF • Audit Logs"]
        LMS["LMS Player • Proctored Quizzes • ZIP Course Packager"]
        FAIR["Digital Innovation Fair • Live Rubric Scoring • DNO Declaration"]
        GOV["Bulk CSV Importers • Attendance • Webinars • Travel Claims"]
        COMM["Forums • Tech Blog • 1-on-1 Mentoring • Helpdesk Tickets"]
    end

    PUB --> SEC
    STU --> SEC
    TCH --> SEC
    JDG --> SEC
    DNO --> SEC
    ADM --> SEC

    SEC --> LMS
    SEC --> FAIR
    SEC --> GOV
    SEC --> COMM
```

### Core Capabilities

- **🎓 Enterprise Learning Management System (LMS):** Rich-text multi-module courses (Quill.js), lesson progress tracking, student notes, reviews, proctored assessments (`proctor.js`), DISC behavioral profiling, and public **Certificate Verification**.
- **📦 Zero-Dependency Course Portability (`.zip`):** One-click course export and restoration packaging structured manifests and inline media assets with conflict-free slug generation and automatic URL remapping.
- **🏆 Digital Innovation Fair (Tech Fair) & Live Judging Engine:** End-to-end project submission, non-destructive edit/update lifecycle, collision-free per-project syncing, multi-judge weighted rubrics, deterministic tie-breakers, **Projector / TV Kiosk Mode** auto-cycling across 23 districts, District/State Gazette CSV exports, and strict **zero-autodeclaration** winner governance.
- **👥 Multi-Tier Role Governance & Capacity Building:** Differentiated **Teacher Authorization Tiers** (`Computer Teacher` vs. `Volunteer Teacher`), **Local Admin** regional oversight with isolated **Lesson Preview Mode**, enterprise **Bulk CSV School/User Importers**, webinar management, batch attendance, surveys, and travel claim workflows.
- **💬 Community, Mentoring & Helpdesk:** Categorized discussion forums, technical blogging platform with bookmarks/moderation, threaded mentor-mentee portals, and a printable Helpdesk ticketing system with similar-issue detection.
- **✉️ Automated Email Notifications (`Auto-Mails`):** Event-driven transactional email engine automating onboarding confirmations, status updates, and stakeholder notifications *(SMTP/credentials strictly excluded)*.
- **📱 Bilingual PWA & Responsive Design System:** Web App Manifest + Service Worker offline support, Dark Mode theme system, and English/Punjabi bilingual toggle.

➡️ Read the full breakdown in [docs/platform-features.md](docs/platform-features.md) and [docs/architecture-case-study.md](docs/architecture-case-study.md).

---

## 👨‍💻 My Role & Engineering Highlights

As **Project Engineer & Lead Developer** at **NIELIT Ropar**, I designed and delivered Mission RAFTAAR's mission-critical workflows:

- **Eliminated Premature Winner Autodeclaration:** Architected dual-state podium segregation (`provisional score candidates` vs. `official declared winners`) ensuring live judge scoring never prematurely crowns winners or State Qualifiers without explicit District Nodal Officer (DNO) authorization, while strictly excluding rejected/revision submissions.
- **Solved Multi-Project Submission Collisions:** Designed isolated participant-project evaluation identities so schools and mentor teachers submitting multiple innovation teams never collide, plus an in-place edit workflow preventing duplicate entries.
- **Optimized Statewide Analytics & Leaderboards:** Replaced $N+1$ database loops in predictive talent pipelines and statewide leaderboards with $O(1)$ bulk associative hydration maps and explicit SQL index hints (`FORCE INDEX`).
- **Protected Leaderboard Integrity with Admin Preview Isolation:** Implemented sandboxed preview execution so admins inspecting courses/quizzes never accrue XP or alter student rankings.
- **Hardened Security Posture:** Enforced strict PDO prepared statements across all database layers, automated CSRF token verification, HTTP-only session cookies, and granular audit logging.

➡️ Read the deep-dive engineering write-up in [docs/my-contribution.md](docs/my-contribution.md) and [docs/architecture-case-study.md](docs/architecture-case-study.md).

---

## 🛠️ Confirmed Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | **PHP 8.0+** (Zero-Framework Modular Architecture) | Server-side application logic across 220+ domain scripts |
| **Database** | **MySQL 5.7+ / MariaDB** via **PDO** | 60+ normalized tables, 100% parameterized prepared statements |
| **Frontend & Styling** | **HTML5**, **Custom CSS3 (`6,600+ LOC`)**, **Vanilla ES6+ JS** | Custom design tokens, Dark Mode, Print Gazettes, Real-time live polling |
| **PWA** | **Web App Manifest + Service Worker** | Installable mobile experience and asset caching |
| **UI Libraries** | **Chart.js**, **Quill.js**, **Fancybox**, **Canvas Confetti**, **Font Awesome** | Analytics visualizations, rich lesson editor, lightboxes, achievements |
| **Packaging & Export** | **PHP `ZipArchive`**, **UTF-8 CSV Streams** | Portable `.zip` course archives & official District/State Gazettes |
| **Security** | **PDO Prepared Statements**, **CSRF Tokens**, **RBAC**, **Audit Logging** | Defense-in-depth access control and input safety |

➡️ Full technical overview in [docs/technology-stack.md](docs/technology-stack.md).

---

## 🖼️ Public UI Screenshots

> *All captures are strictly from **publicly accessible portal views** and verified to contain **zero Personal Identifiable Information (PII)** or internal dashboards.*

| Public Homepage & Aggregate Stats | Four Pillars & 7-Stage Learning Journey |
| :---: | :---: |
| ![Public Homepage](screenshots/landing-page.png) | ![Four Pillars & Learning Journey](screenshots/four-pillars-journey.png) |
| **Pillar 02 — AI & IoT Programme Overview** | **Public Certificate Verification** |
| ![AI & IoT Programme Page](screenshots/ai-iot-pillar.png) | ![Public Certificate Verification](screenshots/certificate-verification.png) |

<details>
<summary>📱 View Mobile Responsive Capture (390px Viewport)</summary>
<br/>
<div align="center">
  <img src="screenshots/mobile-responsive.png" alt="Mission RAFTAAR Mobile Responsive View" width="320" />
</div>
</details>

➡️ Asset index & privacy policy in [screenshots/README.md](screenshots/README.md).

---

## 📈 Programme Impact Across Punjab

- **425 Government Schools** onboarded across **all 23 districts** of Punjab (`356 PM SHRI Schools` + `69 GSSS Schools`).
- **425+ AI & IoT Hardware Kits**, **448+ Educators Trained**, **150+ Innovation Projects**, and **25+ Competitions & Challenges** tracked centrally.
- **2L+ Students Impacted** across AI, Robotics, IoT, Python Programming, and Cyber Safety learning tracks.
- **Statewide Tech Fair Pipeline:** Powers district-level STEM exhibitions culminating in **69 official State Qualifiers** (`23 districts × 3 winners`).

---

## 📂 Repository Structure

```text
mission-raftaar-portal-showcase/
├── README.md                          # Primary portfolio entry point
├── LICENSE                            # MIT License (documentation & portfolio assets only)
├── assets/
│   ├── portfolio-banner.jpg           # Custom showcase hero banner
│   └── README.md                      # Asset attribution & usage notes
├── screenshots/
│   ├── landing-page.png               # Public homepage & stats banner
│   ├── four-pillars-journey.png       # Four Pillars & 7-stage Learning Journey
│   ├── ai-iot-pillar.png              # Pillar 02 programme page
│   ├── certificate-verification.png   # Public certificate lookup tool
│   ├── mobile-responsive.png          # Mobile viewport capture
│   └── README.md                      # Screenshot index & PII-compliance checklist
└── docs/
    ├── project-overview.md            # Institutional context, objectives & statewide scope
    ├── my-contribution.md             # Role & technical ownership as Lead Developer
    ├── platform-features.md           # Full functional breakdown across portal subsystems
    ├── technology-stack.md            # Confirmed stack & conceptual architecture
    └── architecture-case-study.md     # Deep-dive engineering case studies
```

---

## 🔒 Confidentiality & Intellectual Property

- **Proprietary Code Excluded:** Application source code, internal routes, database schemas, environment configs, and server credentials are strictly private and **not present** in this repository.
- **Zero Sensitive Data:** Zero student records, educator phone numbers/emails, Aadhaar IDs, or private institutional views are stored or depicted.
- **Ownership Attribution:** Intellectual property and programme ownership of **Mission RAFTAAR** belong solely to the **Department of School Education, Government of Punjab** and **NIELIT Ropar**. This repository serves strictly as my personal engineering portfolio showcase.

---

## 🙏 Project Leadership & Acknowledgements

Mission RAFTAAR was made possible through institutional vision, academic leadership, and technical guidance across the **Department of School Education, Government of Punjab** and **NIELIT**:

- **[Yunes Khokhar](https://www.linkedin.com/in/faculty-yunes-khokhar-)** *(He/Him)* — *Assistant State Project Director | Assessment Expert | EdTech Expert | Curriculum Developer & Reviewer | Subject Expert | Educational Researcher (16+ Years Experience)*
- **[Dr. Sarwan Singh](https://www.linkedin.com/in/imsarwansingh/)** — *Joint Director at NIELIT, Chandigarh*
- **[Anita Budhiraja](https://github.com/anitabudhiraja)** — *Scientist-E • Associate Dean – Academics • Head of Department (Training), NIELIT (Deemed to be University), Main Campus Ropar*

Grateful also to **NIELIT Ropar** as the implementation partner and the **Department of School Education, Government of Punjab** for spearheading this flagship educational technology initiative.

---

<div align="center">

**Authored & Maintained by [Lovnish Verma](https://github.com/lovnishverma)**  
*Project Engineer & Lead Developer — Mission RAFTAAR Portal (NIELIT Ropar)*  
🌐 Live Portal: [https://missionraftaar.org/](https://missionraftaar.org/)

</div>
