<div align="center">

# Bus-attendance — Real-Time Transit Attendance & Geofenced Student Safety Portal

[![React](https://img.shields.io/badge/Frontend-React_18-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js_Express_4-339933?style=flat-square&logo=node.js)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL_%2B_Supabase_Realtime-4169E1?style=flat-square&logo=postgresql)](https://www.postgresql.org/)
[![AI Vision](https://img.shields.io/badge/Face_AI-Gemini_2.5_%2B_Groq_Qwen-4285F4?style=flat-square&logo=google)](https://ai.google.dev/)
[![WebAuthn](https://img.shields.io/badge/Biometrics-FIDO2_WebAuthn-10B981?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-Proprietary_%2F_Permission_Required-red?style=flat-square)](LICENSE.md)

**Bus-attendance** is a full-stack Progressive Web Application (PWA) and institutional transit attendance verification portal built with **React 18**, **Vite 5**, **Express 4**, **PostgreSQL (`pg`, 11 RLS tables)**, **Supabase Realtime**, **FIDO2/WebAuthn**, **dual-cloud AI Face Verification (Google Gemini 2.5 Flash & Groq Qwen 27B Vision)**, and **Haversine GPS geofencing**. It enables campus transport administrators, bus incharges, and students to execute proxy-proof attendance sessions with biometric, visual, and spatial verification from standard browsers and mobile devices—requiring zero dedicated IoT hardware.


</div>

---

## 1. 📌 Problem Statement & Context

Collegiate and institutional bus networks transport hundreds of students daily across multi-stop routes. Traditional manual attendance and paper manifests introduce critical gaps:

1. **Proxy Attendance & Identity Spoofing**: Paper roll calls and static ID checks allow students to mark attendance for absent peers without physically boarding the bus.
2. **Spatial Spoofing & Coordinate Drift**: Basic check-in forms can be submitted remotely from off-campus locations unless velocity, jitter, and exact distance to the bus/route pickup geofence are verified server-side.
3. **Delayed Attendance Visibility & Roster Friction**: Paper registers provide no live session status for transport administrators (`ADMIN`) and bus incharges (`INCHARGE`), delaying shortage identification and emergency passenger audits.
4. **Account Onboarding & Reset Overhead**: Managing student, incharge, and admin accounts across buses requires verified email OTP enrollment, approval workflows, and secure password recovery.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | Manual Paper Registers | Commercial GPS Vehicle Trackers | Basic QR / Web Check-In Forms | **Bus-attendance Software PWA** |
| :--- | :--- | :--- | :--- | :--- |
| **Boarding Identity Verification** | ❌ Paper checklists; trivial proxy signing | ❌ Tracks vehicle location only, not individual students | ⚠️ Vulnerable to shared screenshots or proxy phones | ✅ **Dual-cloud AI Face Verification (Gemini 2.5 Flash + Groq Qwen 27B Vision) & FIDO2 WebAuthn** |
| **Location Anti-Spoofing** | ❌ None | ⚠️ Vehicle GPS only, no student proximity proof | ❌ Any browser geolocation mock accepted | ✅ **Haversine great-circle geofencing + velocity/jitter verification (`verifier.ts`)** |
| **Hardware Cost per Bus** | ✅ Zero hardware | ❌ Commercial vehicle hardware (`USD 250+` / bus + recurring plans) | ✅ Smartphone / browser only | ✅ **Zero custom hardware (Software PWA on existing smartphones & laptops)** |
| **Real-Time Dispatch Visibility** | ❌ End-of-day paper reconciliation | ⚠️ Fleet corridor map only | ⚠️ Manual page refresh | ✅ **Supabase Realtime subscriptions (`active_sessions`, `attendance_records`, `notifications`) + Leaflet map** |

---

## 3. 💡 Proposed Solution & Architectural Innovation

Bus-attendance combines multi-modal verification, spatial validation, and role-based PWA workflows without proprietary hardware lock-in:

- **Dual-Cloud AI Face & Platform Biometric Verification**: Captures live student verification images via Cloudinary signed uploads and validates identity using direct HTTPS inference against **Google Gemini 2.5 Flash** (`GEMINI_API_KEY`) and **Groq Qwen 27B Vision** (`qwen/qwen3.8-27b`, `GROQ_API_KEY`), paired with hardware-backed **FIDO2/WebAuthn** (`@simplewebauthn/browser` & `@simplewebauthn/server`) passkey/fingerprint verification.
- **Mathematical Haversine Geofencing & Anti-Spoofing Engine**: Calculates the great-circle distance between live student coordinates and the incharge's active bus pickup session/checkpoint in `src/server/attendance/haversine.ts` and `verifier.ts`:
  $$d = 2R \cdot \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)}\right)$$
  where $R = 6,371\text{ km}$, enforcing configured radius thresholds alongside velocity/jitter checks to flag anomalous GPS jumps.
- **Supabase Realtime + PWA Web Push Alerts**: Subscribes React clients directly to `notifications`, `active_sessions`, and `attendance_records` via Supabase Realtime (`src/lib/supabaseRealtime.ts`), backed by the PWA Service Worker (`public/sw.js`) and **Brevo v3** transactional 6-digit email OTP verification (`src/lib/brevo.ts`).
- **3-Role RBAC Portals & Leaflet Route Mapping**: Separate routed portals (`src/App.tsx`) for `ADMIN` (approvals, buses, incharges, students, live monitoring, settings, reports), `INCHARGE` (interactive Leaflet map picker `InchargeMapPickerModal.tsx`, active session start/end, live roster), and `STUDENT` (face/WebAuthn enrollment, attendance verification, bus details, history).

---

## 4. ⚙️ Technical Approach & System Architecture

The application operates across an **Offline-Resilient React PWA Frontend**, an **Express 4 REST API (`server.ts` / Vercel Serverless `api/index.js`)**, and **PostgreSQL (11 RLS Tables) + External AI/Media/Email APIs**.

```mermaid
flowchart TD
    subgraph Client ["React 18 + Vite 5 PWA Client (public/sw.js)"]
        AdminUI["ADMIN Portal (/admin/*)"]
        InchargeUI["INCHARGE Portal & Leaflet Picker (/incharge/*)"]
        StudentUI["STUDENT Biometric & Geo Verify (/student/*)"]
        Realtime["Supabase Realtime Client (src/lib/supabaseRealtime.ts)"]
    end

    subgraph Backend ["Express 4 REST API (/api/* · server.ts / api/index.js)"]
        AuthAPI["JWT (7d) + bcryptjs + Brevo 6-Digit OTP (src/lib/brevo.ts)"]
        BioVerify["FIDO2 WebAuthn (@simplewebauthn/server) & Cloudinary Signer"]
        GeoEngine["Haversine Geofencing & Velocity Checker (verifier.ts)"]
        Storage["PostgresStorageAdapter (pg) / MemoryStorageAdapter (Tests)"]
    end

    subgraph Cloud ["Cloud Persistence & Vision Inference"]
        PG[("PostgreSQL (db/schema.sql — 11 RLS Tables)")]
        VisionAI["Google Gemini 2.5 Flash & Groq Qwen 27B Vision"]
        Cloudinary["Cloudinary Signed Image Storage (src/lib/cloudinary.ts)"]
    end

    AdminUI --> AuthAPI
    InchargeUI --> GeoEngine
    StudentUI --> BioVerify
    BioVerify --> VisionAI
    BioVerify --> Cloudinary
    AuthAPI --> Storage
    GeoEngine --> Storage
    Storage --> PG
    PG -.->|Live Row Events| Realtime
    Realtime --> Client
```

### 📐 High-Level Architectural Flowchart:

1. **Account Onboarding & Approval**: Students request signup OTP (`/api/auth/signup/request-otp`) delivered via Brevo v3, verify the 6-digit code, enroll WebAuthn credentials and reference face images, and await admin approval where required.
2. **Incharge Session Start (`POST /api/attendance/session/start`)**: An `INCHARGE` selects a pickup checkpoint on the Leaflet map (`InchargeMapPickerModal.tsx`), opening an `active_sessions` record broadcast via Supabase Realtime.
3. **Multi-Factor Student Verification (`POST /api/attendance/verify*`)**: Students within the allowed Haversine radius submit FIDO2 WebAuthn assertions and/or live camera frames verified by Gemini 2.5 Flash & Groq Qwen 27B Vision before persisting immutable `attendance_records`.
4. **Audit & Reporting**: Admins and Incharges inspect daily rosters (`/api/admin/attendance/today`, `/api/incharge/reports`), attendance histories, and push notifications (`npm test` runs `vitest` against `MemoryStorageAdapter`).

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **Elimination of Hardware CapEx**: Replaces commercial bus RFID/GPRS hardware with a pure browser PWA running on standard smartphones and college IT infrastructure.
- **Multi-Layer Proxy Prevention**: Combines Haversine spatial bounds, velocity/jitter anomaly checks, FIDO2 hardware passkeys, and dual-vision AI face validation on every attendance verification.
- **Role-Isolated Governance**: Strictly partitions admin approvals, route management, incharge session controls, and student self-service across 3 RBAC tiers (`ADMIN`, `INCHARGE`, `STUDENT`) backed by PostgreSQL Row-Level Security (`db/schema.sql`).
- **Dual-Environment Execution & Testing**: Runs natively via Express (`npm run dev` on port `3001` + Vite `:5173`), compiles via `esbuild` into `api/index.js` for Vercel serverless (`vercel.json`), and validates business logic offline with `vitest` (`MemoryStorageAdapter`).

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Zero Hardware Maintenance**: Avoids SIM renewals, RFID card replacements, and embedded microcontroller servicing across the bus fleet.
- **Stateless Serverless & Connection Pooling**: Express API routes bundle to Vercel serverless functions (`npm run build`) alongside `pg` connection pooling against PostgreSQL / Supabase.
- **Automated Regression Verification**: Local development and CI pipelines verify geofencing math, verification rules, and API logic with `npm test` (`vitest run`).
- **Configurable Verification Modes**: Supports configurable geofence radius thresholds, checkpoint overrides (`/api/checkpoints`), WebAuthn resets, and face re-enrollment directly from the admin portal.

---

## Author & Engineering Credentials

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
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>
