# Architectural Case Studies

[← Back to Main README](../README.md)

> This document highlights selected **non-confidential engineering challenges** solved while scaling the **Mission RAFTAAR** platform across Punjab's government school ecosystem. No proprietary code, table names, or internal endpoints are disclosed.

---

## Case Study 1: Preventing Premature Winner Autodeclaration in Live Statewide Judging

### Problem
During live multi-judge rubric evaluations across 23 districts, real-time scoreboards automatically sorted contestants by average marks. If top-scored rows automatically populate official podiums or `"State Qualifier"` badges during partial judging—or if a project later rejected by moderation retains stale evaluation rows—official ceremonies and public screens display inaccurate winners.

### Solution Architecture
- **Dual-State Podium Separation:** Decoupled **Live Score Candidates** (computed dynamically from evaluated rubrics) from **Officially Declared Winners** (stored only upon explicit DNO/Admin governance action).
- **Multi-Layer Exclusion Guards:** Enforced status-consistency checks at both aggregation and synchronization boundaries so rejected or revision-pending submissions are strictly excluded, and clearing a rejected entry invalidates stale evaluation artifacts.
- **UI & Gazette Transparency:** Updated live podiums, scoreboard rows, projector kiosk mode, and CSV Gazette exports to clearly display `"Score Rank #X (Pending Declaration)"` until the responsible District Nodal Officer clicks **Declare Winners (#1, #2, #3)**.

### Outcome
Eliminated false/premature winner announcements during live district exhibitions across Punjab while preserving instant score transparency for judges and audiences.

---

## Case Study 2: Collision-Free Multi-Project School Submissions & Non-Destructive Edits

### Problem
In large school innovation fairs, a single school mentor or teacher account frequently registers multiple independent student teams. Linking contest evaluation records directly to the registering teacher's user ID caused project collisions where Project B could overwrite or collide with Project A's evaluation state, and teachers lacked a clean way to revise entries without deleting and re-submitting.

### Solution Architecture
- **Deterministic Per-Project Evaluation Identity:** Associated each unique project registration identifier (`TF26-...`) with an isolated participant evaluation identity during contest synchronization, ensuring zero collisions even when 5+ teams share one UDISE school code and guide teacher.
- **In-Place Edit/Update Workflow:** Added a clean modification pipeline preserving the project's unique registration ID, review trail, and evaluation integrity without creating duplicate records.

---

## Case Study 3: Eliminating $N+1$ Query Bottlenecks in Statewide Analytics & Leaderboards

### Problem
With tens of thousands of enrolled students, educators, schools, and completion logs spanning 23 districts, naive per-row SQL lookups inside dashboard loops (e.g., Predictive Talent Pipeline and Statewide Leaderboards) caused linear latency degradation under concurrent load.

### Solution Architecture
- **$O(1)$ In-Memory Hydration Maps:** Replaced nested per-user/per-district queries with bulk pre-fetched associative maps indexed by normalized IDs, reducing database round-trips from $O(N)$ to $O(1)$ per request.
- **Index-Directed Leaderboard Scans & Public Stats Caching:** Tuned ranking queries to use explicit index paths alongside lightweight filesystem stats caching for high-traffic public landing views.

---

## Case Study 4: Admin Lesson Preview Sandbox Isolation

### Problem
When State Admins or Local Admins inspected live student lessons and interactive quizzes to verify curriculum quality, their actions originally triggered standard progression hooks—awarding XP points, logging quiz completions, and polluting competitive student leaderboards.

### Solution Architecture
- **Role-Aware Preview Bypass:** Implemented an execution sandbox flag across lesson completion and gamification entry points for administrative previewers, allowing full UI/UX verification of quizzes and course content with **zero state mutation** on live student metrics.

---

## Case Study 5: Zero-Dependency Portable Course Packaging (`.zip`)

### Problem
Deploying curated AI, Robotics, and Python curricula across staging, training workshops, and production portals required migrating rich HTML lessons, embedded Quill inline images, downloadable lab sheets, and thumbnails without broken asset links.

### Solution Architecture
- **Self-Contained Archive Engine:** Built native PHP `ZipArchive` export and import tooling generating a structured JSON manifest alongside segregated asset directories (`thumbnails/`, `course_files/`, `lesson_files/`, `inline_images/`), automatically generating conflict-free slugs and rewriting embedded media URLs upon import.
