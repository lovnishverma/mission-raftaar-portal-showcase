# Platform Features & Subsystems

[← Back to Main README](../README.md)

---

## Overview

Spanning **236+ source files** and **81,800+ lines of code**, the Mission RAFTAAR portal operates as a full-lifecycle EdTech and Innovation Management ecosystem. Below is a verified capability breakdown grouped by functional subsystem *(with sensitive institutional endpoints, internal schemas, and private data intentionally omitted)*.

---

## 1. Public Programme Portal & Verification Showcase

- **Institutional Front Door:** Responsive homepage featuring live cached statewide counters, the **Four Pillars of RAFTAAR**, interactive 5-step Learning Journey, public notices, and programme pages (*Teach Tech, AI & IoT, Innovate, Secure, About, Impact, Resources, Gallery*).
- **Public Certificate Verification (`Verify Certificate`):** Independent credential lookup allowing institutions and third parties to verify authenticity of issued digital certificates.
- **PWA & Dark Mode Support:** Installable web app experience (`manifest.json` + service worker caching) with persistent Light/Dark theme switching across desktop and mobile viewports.

---

## 2. Learning Management System (LMS) & Assessment Suite

- **Structured Course Player:** Multi-module courses with rich HTML lesson content (Quill editor integration), downloadable reference resources, personal student study notes, and course reviews.
- **Interactive Assessments & Proctored Quizzes:** Configurable assessments and timed quizzes enhanced with client-side anti-cheat / focus-monitoring proctoring (`proctor.js`).
- **Verifiable Digital Certificates:** Automated/admin-governed certificate issuance tied to completion milestones and contest achievements.
- **Portable Course Backup & Restore (`.zip`):** Full course export into self-contained `.zip` bundles (`manifest.json` + thumbnails, lesson media, inline images) with one-click cross-instance import and automatic media path remapping.
- **Admin Preview Mode Isolation:** Allows State Admins and Local Admins to audit lessons and quizzes without triggering student XP gains, completion records, or leaderboard corruption.

---

## 3. Gamification, DISC Profiling & Talent Pipeline

- **Points, Badges & Statewide Leaderboards:** Real-time achievement tracking and badges engineered with optimized SQL queries and $O(1)$ lookup maps to sustain fast rendering across large statewide cohorts.
- **DISC Aptitude & Behavioral Profiling:** Integrated student and teacher DISC assessment modules feeding structured personality/learning insights back into educator and admin views.
- **Predictive Talent Pipeline:** Multi-dimensional student segmentation and district-level filtering enabling coordinators to identify high-potential innovators across Punjab.

---

## 4. Digital Innovation Fair (Tech Fair) & Live Judging Platform

Built to power Punjab's district-to-state **Digital Innovation Fair**:

- **Team Registration & Non-Destructive Edit/Update Lifecycle:** Teachers and schools can submit student innovation projects (Hardware/IoT/AI/Robotics), receive unique District Registration IDs (`TF26-...`), and cleanly modify/update project details without generating duplicate entries or losing review state.
- **Collision-Free Multi-Project Syncing:** Guarantees multiple projects submitted by the same school or mentor teacher remain cleanly isolated in evaluation queues without account collisions.
- **Real-Time Multi-Judge Rubric Scoring:** Live scoring interface supporting weighted rubrics (*Innovation, Technical Implementation, Social Utility, Presentation/Demo*), automatic multi-judge averaging, and instant live leaderboard refreshes.
- **Deterministic Tie-Breaking Engine:** Automatically resolves equal total scores using Criterion #1 (*Innovation*) score superiority, followed by earliest verified registration timestamp, with transparent badge tooltips explaining every tie resolution.
- **Strict Human-in-the-Loop Winner Governance (*Zero Autodeclaration*):**
  - Entering rubric marks ranks contestants provisionally (*Score Rank #1, #2, #3 — Pending Declaration*) and **never autodeclares winners or State Qualifiers**.
  - Podiums, winner badges, and official qualification statuses activate **strictly** upon explicit approval by the District Nodal Officer (DNO) or State Admin, while automatically excluding `rejected` or `needs_revision` submissions at both database and UI layers.
- **Projector / TV Kiosk Mode & Official Gazette Exports:** Full-screen auto-cycling display cycling across all 23 districts for physical event halls, plus one-click District and Statewide (`69 State Qualifiers`) Gazette CSV/Excel downloads.

---

## 5. Multi-Tier Institutional Governance & Onboarding

- **Six-Tier RBAC Architecture:**
  - **Admin & Local Admin:** System-wide analytics, audit logs, bulk imports, content governance, and survey management.
  - **District Nodal Officers (DNO):** District-scoped visibility across schools, teacher completions, DISC analytics, and official district winner declarations.
  - **Judges:** Focused evaluation workspace and live rubric grading queue.
  - **Teachers (*Computer Teacher vs. Volunteer Teacher tiers*):** Differentiated permissions for batch management, student mentoring, gradebook exports, and travel claim submissions.
  - **Students:** UDISE-linked learning, contest participation, and portfolio tracking.
- **Enterprise Bulk CSV Importers:** Fault-tolerant bulk onboarding pipelines for schools and users with automated credential generation, district normalization across spelling variants of all 23 Punjab districts, and HTML import summaries.
- **Training Batches, Webinars & Travel Claims:** End-to-end administration of live webinars, batch attendance tracking, surveys, and educator travel claim workflows.

---

## 6. Community, Mentoring & Helpdesk Ecosystem

- **Technical Discussion Forums:** Categorized Q&A and peer discussion threads across teachers and learners.
- **Student & Educator Tech Blog:** Publishing workflow with bookmarks, likes, and moderation controls.
- **Integrated Support Helpdesk:** Structured support ticketing with real-time similar-issue suggestions, attachment handling, printable tickets, and threaded staff responses.
- **1-on-1 Mentoring Threads:** Direct mentor-mentee communication channels linked to courses and innovation projects.

---

## 7. Automated Email & Notification System (`Auto-Mails`)

To keep students, educators, school coordinators, and administrators informed across statewide operations without manual follow-ups, the portal includes an **automated email dispatch system**:

- **Event-Driven Transactional Emails:** Automatically dispatches structured email notifications across key portal workflows (such as account onboarding/registration confirmations, credential/access notices, submission & status updates, and helpdesk/support activity — *confirm exact active triggers as needed*).
- **Role-Aware Stakeholder Communication:** Delivers timely updates tailored to participating students, teachers, evaluators, and institutional coordinators without manual intervention.
- **Template & Branding Consistency:** Uses structured HTML email layouts aligned with Mission RAFTAAR institutional communication standards.
- **Security & Privacy Safeguards:** All SMTP relay settings, sender credentials, environment secrets, internal mail logs, and recipient addresses are strictly excluded from this public repository.
