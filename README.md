# RevOps SQL Studio — Zero to Job-Ready SQL Lab

A 100% static, single-file interactive SQL learning application powered by **SQLite WebAssembly (sql.js v1.12.0)**.

## Features
- **Zero Backend / Zero Build Step:** Host directly on GitHub Pages.
- **11 Modules & 35 Auto-Graded Challenges:** From absolute basics (`SELECT *`) to CTEs, deduplication, window functions, and interview capstones.
- **8-Table Synthetic RevOps Database:** `field_reps`, `clinics`, `leads`, `clinic_visits`, `daily_rep_activity`, `camp_bookings`, `sf_pipeline`, and `support_tickets`.
- **SQL Basics Primer:** Visual Google Sheets analogy, PK/FK guide, and inline SVG ER diagram.
- **Built-in Playground & Cheat Sheet:** CSV export, query history, execution order diagram, and friendly error translator.

## Local Preview
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000` in your browser.
