<div align="center">

# 🚌 Bus-attendance — College Bus Attendance System

**Real-time Progressive Web App (PWA) for morning & evening transit attendance verification, route roster tracking, and fleet analytics.**

[![React](https://img.shields.io/badge/Frontend-React_18_%2B_TypeScript-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Express_4_%2B_Vercel_Serverless-339933?style=flat-square&logo=node.js)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_15_%2B_Supabase_Realtime-4169E1?style=flat-square&logo=postgresql)](https://www.postgresql.org/)
[![AI Vision](https://img.shields.io/badge/Face_AI-Gemini_2.5_Flash_%2B_Groq_Qwen-4285F4?style=flat-square&logo=google)](https://ai.google.dev/)
[![WebAuthn](https://img.shields.io/badge/Biometrics-FIDO2_WebAuthn-10B981?style=flat-square)](https://webauthn.io/)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)](LICENSE.md)

</div>

---

## Visual Preview

> *Progressive Web App with role-based portals (`ADMIN`, `INCHARGE`, `STUDENT`), interactive Leaflet checkpoint mapping, dual-cloud AI facial verification, and Supabase Realtime session broadcasting — engineered to replace dedicated RFID/GPS hardware.*

---

## Existing Solutions & Critical Gaps

| Existing Approach | Critical Operational & Security Gaps |
| :--- | :--- |
| **Paper Registers & Manual Roll Calls** | Slow boarding queues, illegible entries, manual aggregation errors, and zero real-time visibility for transport administrators. |
| **Dedicated RFID / Smartcard Readers** | High hardware procurement and maintenance costs per bus, plus vulnerability to buddy-punching (students tapping a friend's card). |
| **Basic QR / Static OTP Check-ins** | Easily shared via messaging apps, allowing remote proxy attendance without physical presence at the bus pickup checkpoint. |
| **Single-Factor Selfie Apps** | Vulnerable to photo-of-photo screen-replay attacks and GPS spoofing apps when not paired with liveness, velocity, and device-bound biometrics. |

---

## Proposed Solution

**Bus-attendance** replaces dedicated bus hardware with a zero-install **Progressive Web App (PWA)** (`public/sw.js`) that enforces **multi-factor physical presence** before recording morning or evening transit attendance:

1. **Geofenced Checkpoint Verification**: Bus incharges pin exact pickup coordinates on an interactive Leaflet map (`InchargeMapPickerModal.tsx`), and students must fall within the configured Haversine radius with valid GPS accuracy and realistic travel velocity (`src/server/attendance/verifier.ts`).
2. **Dual-Cloud AI Face & Liveness Matching**: Live camera captures are verified against enrolled reference portraits using round-robin failover between **Google Gemini 2.5 Flash** and **Groq Qwen 27B Vision** (`src/lib/faceVerification.ts`).
3. **Hardware-Backed FIDO2 / WebAuthn**: On-device platform authenticators (Android fingerprint / iOS TouchID & FaceID) bind attendance to the student's physical device (`src/lib/webauthn.ts`).
4. **Real-Time Fleet & Roster Sync**: Supabase Realtime (`src/lib/supabaseRealtime.ts`) streams live `active_sessions`, `attendance_records`, and `notifications` across `ADMIN`, `INCHARGE`, and `STUDENT` portals.

---

## Technical Approach & System Architecture

```mermaid
flowchart TD
    subgraph Client ["React 18 + Vite 5 PWA Client (public/sw.js)"]
        AdminUI["ADMIN Portal (/admin/*)"]
        InchargeUI["INCHARGE Portal & Leaflet Picker (/incharge/*)"]
        StudentUI["STUDENT Biometric & Geo Verify (/student/*)"]
        Realtime["Supabase Realtime Client (src/lib/supabaseRealtime.ts)"]
    end

    subgraph Backend ["Express 4 REST API (/api/* · server.ts / api/index.js)"]
        AuthAPI["JWT + bcryptjs + Brevo 6-Digit OTP (src/lib/brevo.ts)"]
        BioVerify["FIDO2 WebAuthn & Cloudinary Signed Pipeline"]
        GeoEngine["Haversine Geofencing & Velocity Checker (verifier.ts)"]
        Storage["PostgresStorageAdapter (pg) / MemoryStorageAdapter"]
    end

    subgraph Cloud ["Cloud Persistence & Vision Inference"]
        PG["PostgreSQL (db/schema.sql — 11 RLS Tables)"]
        VisionAI["Google Gemini 2.5 Flash & Groq Qwen 27B Vision"]
        Cloudinary["Cloudinary Signed Media Storage (src/lib/cloudinary.ts)"]
    end

    AdminUI --> AuthAPI
    InchargeUI --> GeoEngine
    StudentUI --> BioVerify
    BioVerify --> VisionAI
    BioVerify --> Cloudinary
    AuthAPI --> Storage
    GeoEngine --> Storage
    Storage --> PG
    PG -.->|"Live Row Events"| Realtime
    Realtime --> Client
```

---

## Impact

- **Eliminates Proxy & Buddy-Punching**: Combines Haversine geofencing, `120 km/h` velocity-jump anti-spoofing, dual-cloud AI face liveness, and FIDO2 WebAuthn device binding.
- **Zero Dedicated Hardware Cost**: Runs on existing student and incharge smartphones as an installable PWA, removing the need for per-bus RFID readers or proprietary GPS trackers.
- **Instant Institutional Visibility**: Replaces end-of-day manual spreadsheets with live Supabase Realtime rosters and automated IST daily fleet reports (`src/server/reports/generator.ts`).

---

## Key Features

- **Dual-Cloud AI Face Verification & Anti-Spoofing**: Validates live camera selfies against enrolled student reference portraits using round-robin load balancing and automated failover between **Google Gemini 2.5 Flash** (`gemini-2.5-flash`) and **Groq Cloud Vision** (`qwen/qwen3.8-27b`), paired with 128-dimensional Euclidean/cosine descriptor matching and screen-replay liveness checks (`src/lib/faceVerification.ts`).
- **Hardware-Backed FIDO2 / WebAuthn Biometrics**: Enforces native on-device platform authenticators (Android fingerprint / iOS TouchID & FaceID) via `@simplewebauthn/browser` and `@simplewebauthn/server` with cryptographic challenge-response attestation (`src/lib/webauthn.ts`).
- **Haversine GPS Geofencing & Anti-Spoofing Engine**: Computes great-circle distances ($R = 6,371\text{ km}$) against active bus pickup checkpoints (`src/server/attendance/haversine.ts`, `verifier.ts`), enforcing configurable radius bounds, GPS accuracy ceilings, velocity jump thresholds (`120 km/h` teleportation detection), and jitter spread checks.
- **3-Tier RBAC Portals & Interactive Route Mapping**: Isolates workflows across `ADMIN` (student approvals, bus fleet & incharge assignments, live monitoring, geofence settings, reports), `INCHARGE` (interactive Leaflet checkpoint picker via `InchargeMapPickerModal.tsx`, dynamic session start/end, live roster), and `STUDENT` (enrollment, verification, bus details, attendance history).
- **Real-Time Transit Sync, Email OTP & Signed Media Pipeline**: Streams live `active_sessions`, `attendance_records`, and `notifications` updates via Supabase Realtime (`src/lib/supabaseRealtime.ts`), backed by PWA service worker caching (`public/sw.js`), **Brevo v3** 6-digit email OTP verification (`src/lib/brevo.ts`), and **Cloudinary** signed HTTPS image uploads (`src/lib/cloudinary.ts`).
- **PostgreSQL Row-Level Security & IST Analytics**: Persists commuter rosters, rotating session codes, and daily IST attendance reports across 11 RLS-enabled PostgreSQL tables (`db/schema.sql`, `src/server/reports/generator.ts`).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend & PWA** | React 18, TypeScript, Vite 5, React Router 6, Tailwind CSS, Lucide React, Service Worker (`public/sw.js`) |
| **Mapping & Time** | Leaflet (`leaflet`), `date-fns`, `date-fns-tz` (`Asia/Kolkata` IST scheduling) |
| **Backend & API** | Node.js, Express 4, `tsx`, `esbuild` (Vercel Serverless bundle `api/index.js`), JWT (`jsonwebtoken`), `bcryptjs` |
| **Biometrics & AI** | `@simplewebauthn/browser`, `@simplewebauthn/server`, Google Gemini 2.5 Flash Vision, Groq Cloud (`qwen/qwen3.8-27b`) |
| **Database & Realtime** | PostgreSQL (`pg`, 11 RLS tables), Supabase Realtime (`@supabase/supabase-js`) |
| **Media & Communications** | Cloudinary Signed Uploads (`src/lib/cloudinary.ts`), Brevo v3 Transactional Email (`src/lib/brevo.ts`) |
| **Testing** | Vitest (`MemoryStorageAdapter` verification & transit synchronization suites) |

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

This project is governed by a **Proprietary and Strictly Restricted Software License**. See [LICENSE.md](LICENSE.md) for full terms and licensing inquiries.

<!--
SEO & Recruiter Metadata:
Project: Bus-attendance — College Bus Attendance System
Author: Tharunkumar K (V.S.B. Engineering College, Karur | B.Tech IT 2024–2028)
Category: Full-Stack PWA, Institutional Transit Verification, Biometric & Geofenced Attendance Platform
Core Technologies: React 18, TypeScript, Vite 5, Node.js, Express 4, PostgreSQL (11 RLS Tables), Supabase Realtime, FIDO2/WebAuthn (@simplewebauthn), Google Gemini 2.5 Flash Vision, Groq Qwen 27B Vision, Haversine GPS Geofencing, Leaflet, Cloudinary, Brevo v3 OTP, Vercel Serverless, Vitest
Key Capabilities: Morning & Evening Transit Sessions, Anti-Spoofing Location & Velocity Verification, Dual-Cloud AI Face Matching, Platform Biometric Passkeys, 3-Role RBAC (Admin, Incharge, Student), Real-Time Route Roster Tracking, Fleet Attendance Analytics
-->