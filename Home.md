# Welcome to the RoadSync AI Road Solution Wiki

**RoadSync AI Road Solution** is a hackathon-winning, AI-powered GIS & 3D Subsurface Intelligence Platform built by Civil Engineering students of **TKM College of Engineering, Kollam (Karicode)** at **INCEPTION** (ICMSC 2026 Pre-Conference National-Level 24-Hour Interdisciplinary Hackathon, 12–13 December 2026), mentored by **Gokul B** using **Google Antigravity**.

---

## 1. Why RoadSync AI?
Public roads are frequently excavated repeatedly by different utility agencies (water supply, electricity, telecom, drainage) shortly after resurfacing. **RoadSync AI Road Solution** maintains a persistent digital memory for every road corridor—seeded with **Karicode Main Road (`R-104`)**—so authorities, utility departments, contractors, and citizens coordinate before digging.

---

## 2. Core Modules

| Module | Route(s) | Description |
| :--- | :--- | :--- |
| **2D GIS Corridor Map** | `/gis`, `/map` | Leaflet + OpenStreetMap visualization of road segments, utility lines, dig zones, and conflict hotspots. |
| **3D Subsurface Twin** | `/subsurface-3d` | Interactive Three.js visualization of underground utility layers and excavation depths. |
| **AI Document Reader** | `/documents` | Extracts structured project/excavation data from PDF, DOCX, and TXT reports (`@google/genai` + deterministic fallbacks). |
| **Conflict & Moratorium Engine** | `/conflicts`, `/permissions` | `@turf/turf` spatial overlap checks + policy thresholds (`MORATORIUM_DAYS`, `SCHEDULE_BUFFER_DAYS`, `REPEATED_EXCAVATION_COUNT`). |
| **Joint Scheduling & What-If Costs** | `/scheduling`, `/cost-optimisation`, `/what-if` | Aligns multi-department works within coordination windows and models bundled trenching savings. |
| **Contractors, Reports & Audit** | `/contractors`, `/reports`, `/log-history` | Contractor tracking, `pdfkit` report generation, and full operational audit logs. |
| **Citizen Transparency & QR Portal** | `/public/road/:publicToken`, `/public/road-certificate/:slug`, `/citizen/road/:publicToken`, `/public/report-issue`, `/public/track-complaint` | Public QR-linked road history certificates and citizen complaint reporting/tracking without login. |

---

## 3. Architecture & Stack
* **Frontend:** React 18, Vite 6, Tailwind CSS v4, React Router v7, Leaflet (`react-leaflet`), Three.js, Recharts, Lucide React
* **Backend:** Node.js, Express 4, built-in `node:sqlite`, `@turf/turf`, `@google/genai`, `multer`, `pdf-parse`, `mammoth`, `pdfkit`, `qrcode`, `bcrypt`, `jsonwebtoken`
* **Database:** Zero-setup local SQLite (`backend/data/road_memory.sqlite`, auto-created and auto-seeded on first boot)

---

## 4. Team & Mentorship (TKM College of Engineering, Kollam)

### Hackathon Team (Co-Authors)
* **Adithyan** *(Team Lead)* — Frontend & Dashboard Lead (`React, Vite, Tailwind CSS, Recharts`)
* **Vishnu** — GIS & Spatial Logic Lead (`Leaflet, OpenStreetMap, @turf/turf`)
* **Abhinav SD** — Backend & Database Lead (`Node.js, Express.js, node:sqlite`)
* **Harishanth AK** — AI Agent & Reporting Lead (`Gemini API gemini-2.5-flash, pdfkit`)

### Coach & System Architect (Non-Attending Mentor)
* **Gokul B** (`@gokulblee-code`) — Project Mentor & System Architect (`Git, Google Antigravity, Full-Stack Integration`)

---

## 5. License
Licensed under the **Apache License 2.0** (`LICENSE` in the repository root).
