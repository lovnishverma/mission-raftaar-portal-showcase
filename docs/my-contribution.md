# My Contribution — Project Engineer & Lead Developer

[← Back to Main README](../README.md)

---

## 1. Role Summary

| Field | Details |
| :--- | :--- |
| **Contributor** | Lovnish Verma ([GitHub: @lovnishverma](https://github.com/lovnishverma)) |
| **Professional Designation** | Project Engineer |
| **Organization** | NIELIT Ropar *(Implementation Partner)* |
| **Project Role** | Lead Developer — Mission RAFTAAR Portal |
| **Live Portal** | [https://missionraftaar.org/](https://missionraftaar.org/) |
| **Engineering Footprint** | Led architecture & implementation across **81,800+ LOC** (**236+ core source files**) |

> *"I served as the Project Engineer and Lead Developer for the Mission RAFTAAR portal, implemented by NIELIT Ropar for the Department of School Education, Government of Punjab. I architected and delivered the end-to-end digital platform—spanning a statewide LMS, multi-tier institutional governance, and a real-time multi-district Digital Innovation Fair judging engine."*

---

## 2. Core Engineering Responsibilities

Working at **NIELIT Ropar** as the implementation partner for the **Department of School Education, Government of Punjab**, I owned the technical execution of the platform from architecture through live statewide event operations:

- **End-to-End Portal Architecture:** Architected and maintained a cohesive **zero-framework PHP 8 + MySQL (PDO) + Vanilla CSS/JS** codebase exceeding **81,800 lines of code across 236+ files** covering public outreach, learning delivery, community collaboration, and statewide innovation fairs.
- **Multi-Role Institutional Access Design:** Built segregated RBAC portals for **6+ stakeholder roles**—State Admins, Local Admins (re-architected from legacy coordinator roles), District Nodal Officers (across 23 Punjab districts), Judges, Differentiated Teacher Tiers (Computer vs. Volunteer Teachers), and UDISE-mapped Students.
- **Live Tech Fair & Judging Systems:** Engineered the complete Digital Innovation Fair registration, edit/update lifecycle, multi-judge weighted rubric scoring engine, deterministic tie-breaking algorithm, Projector/TV Kiosk Mode, Gazette exports, and DNO winner governance.
- **Scale & Query Performance Engineering:** Eliminated $N+1$ query bottlenecks using $O(1)$ associative hydration maps, optimized leaderboard indexing for statewide user cohorts, and implemented lightweight stats caching for homepage spikes.
- **Security Hardening & Data Integrity:** Enforced 100% PDO prepared statements, site-wide CSRF token validation, HTTP-only sessions, audit logging, and Admin Preview Mode isolation.

---

## 3. Verified Technical Highlights

### Architecture & Platform Modernization
- **Role Restructuring & Fuzzy Routing:** Migrated legacy coordinator accounts cleanly into the **Local Admin** tier with resilient routing normalization, and segmented educator permissions (`Computer Teacher` vs. `Volunteer Teacher`) so sensitive approval/gamification capabilities stay strictly governed.
- **Zero-Dependency Course Backup & Portability:** Engineered one-click `.zip` course packaging (`manifest.json` + media directories) and automated restoration with dynamic slug generation and inline rich-text image URL remapping across instances.
- **Responsive Design System & PWA:** Built a custom CSS custom-property design system (`6,600+ LOC`) supporting Dark Mode, print-ready Official Gazettes, and Progressive Web App (`manifest.json` + service worker) support without Tailwind/Bootstrap build chains.

### High-Stakes Event & Workflow Delivery
- **Zero-Autodeclaration Winner Governance:** Redesigned evaluation and podium synchronization so live judge scoring strictly computes **provisional score rankings** while withholding official `#1 / #2 / #3` winner and **State Qualifier** badges until explicit District Nodal Officer (DNO) / Admin declaration.
- **Submission Isolation & Integrity Guards:** Resolved multi-project submission collisions per school/guide, enforced bidirectional status synchronization across administrative consoles, and implemented strict filtering to guarantee rejected or under-revision projects never appear on live leaderboards or podiums.
- **Non-Destructive Registration Editing:** Enabled students and teachers to cleanly edit/update active Tech Fair entries without generating duplicate records or losing assigned unique registration numbers.

### Performance, Intake & Tooling
- **Enterprise Bulk CSV Onboarding:** Built multi-record school and user intake engines featuring automated password generation, district spelling normalization across all **23 Punjab districts**, auto-enrollment targeting, and clear HTML validation reports.
- **Automated Verification Suites:** Authored repeatable CLI test suites verifying leaderboard integrity, rejected-entry exclusion, multi-project isolation, and zero-autodeclaration invariants before live statewide rollouts.

---

## 4. Attribution & Confidentiality Boundaries

- **Institutional Ownership:** Mission RAFTAAR is a flagship initiative of the **Department of School Education, Government of Punjab**, implemented by **NIELIT Ropar**. All proprietary source code, database schemas, credentials, and stakeholder data remain strictly confidential and excluded from this repository.
- **Portfolio Purpose:** This repository showcases my engineering leadership, system design, and non-confidential technical contributions as Lead Developer.
