# Advanced Business Website Development — ẨN Board Game Full-Stack E-Commerce Platform

**Live Demo:** https://an-boardgame.vercel.app/  
**Course:** Advanced Business Website Development (`261BIE503103` — Group 04 · Grade **8.6/10 A**) · University of Economics and Law (VNU-HCM)  
**Project:** Full-stack E-Commerce & Interactive Product Platform for *"ẨN: Mật Án Lệ Chi Viên"* (Vietnamese Historical Detective Board Game) built with **Angular 18**, **Node.js / Express**, **MongoDB**, and **Vercel**.

---

## 1. Architecture & System Scope
```text
├── my-app/                # Frontend SPA (Angular 18, TypeScript, RxJS, 3D model-viewer)
├── my-server-mongodb/     # Backend RESTful API (Node.js + Express, 75 endpoints, JWT, Multer)
├── database-backup/       # MongoDB backup (14 collections JSON + restore-database.js)
├── vercel.json            # SPA production build & routing configuration
└── README.md              # Architecture, setup & QA documentation
```

### Tech Stack
- **Frontend:** Angular 18, TypeScript, RxJS, HTML5/CSS3, `@google/model-viewer` interactive `.glb` 3D artifact preview.
- **Backend:** Node.js, Express.js (**75 RESTful API endpoints**), JWT Authentication, SHA-256 password hashing, Multer (50MB return-proof upload), CORS.
- **Database:** MongoDB (`AnBoardGameData`) with **14 normalized collections** (`products`, `categories`, `orders`, `users`, `admins`, `addresses`, `vouchers`, `reviews`, `blogs`, `user_blog_submissions`, `return_requests`, `inventory_transactions`, `invoices`, `advisor_tickets`).

---

## 2. Product Analysis, Core Modules & UAT Highlights
- **Market & Business Analysis:** Global board game market sizing (`$15.83B` in 2025 → `$39.34B` by 2034, CAGR `10.7%`) and Vietnam e-commerce growth (`16.2B VND`, `+17.98% QoQ`), translated into end-to-end **BPMN**, **Use Case**, **DFD (Context / Level 0 / Level 1)**, and **ERD** models.
- **Customer & Order Experience:** Storyline-driven storefront, interactive 3D case room, **Guest Checkout** with 6-digit **OTP activation** (15-min expiry), protected order lookup (HTTP `403` phone mismatch guard), cached shipping address service, and voucher validation rules.
- **AI & Return Governance:** **"Thư Đồng" AI Chatbot** (700-char input guard + sentiment/profanity moderation filter) and mandatory image-proof **Return / Refund workflow**.
- **Admin Back-Office & WMS:** Revenue KPI dashboard, real-time stock ledger (`inventory_transactions`), order cancellation/return approval, voucher/flash-sale management, and advisor support tickets.
- **QA & Security Testing:** **74 structured UAT test cases across 10 functional modules** covering Happy Path flows, boundary/error states (`400`/`401`/`403`/`404`), `adminAuthGuard`, JWT role enforcement, and stripped `passwordHash` API responses.

---

## 3. Local Setup & Run Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) running at `mongodb://127.0.0.1:27017`

### Step 1: Restore MongoDB Database (14 Collections)
```bash
node database-backup/restore-database.js
```

### Step 2: Start Backend API Server (`http://localhost:3002`)
```bash
cd my-server-mongodb
npm install
npm start
```

### Step 3: Start Angular 18 Frontend (`http://localhost:4200`)
```bash
cd my-app
npm install
npm start
```

### Demo Accounts
- **Customer:** `0704477397` / `123456`
- **Admin:** `admin` / `admin123`
