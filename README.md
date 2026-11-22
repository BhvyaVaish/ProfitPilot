<div align="center">

# 🚀 ProfitPilot

### *AI-Driven Business Intelligence & Retail Management for Indian MSMEs*

[![Official Website](https://img.shields.io/badge/Official_Website-profitpilotio.vercel.app-2563eb?style=for-the-badge&logo=vercel&logoColor=white)](https://profitpilotio.vercel.app/)
[![Author](https://img.shields.io/badge/Crafted_By-Bhvya_Vaish-0f172a?style=for-the-badge&logo=linkedin&logoColor=0077b5)](https://www.linkedin.com/in/bhvya-vaish/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=for-the-badge)](https://opensource.org/licenses/MIT)

<br/>

[![Live Deployment](https://img.shields.io/badge/Deployment-Live%20on%20Vercel-success?style=flat-square&logo=vercel)](https://profitpilotio.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Cloud Firestore](https://img.shields.io/badge/Database-Cloud_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/docs/firestore)
[![Firebase Auth](https://img.shields.io/badge/Auth-Firebase_Auth-FFA000?style=flat-square&logo=firebase&logoColor=white)](https://firebase.google.com/docs/auth)
[![Google Gemini AI](https://img.shields.io/badge/AI-Google_Gemini-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![PWA Ready](https://img.shields.io/badge/PWA-Installable-purple?style=flat-square&logo=pwa&logoColor=white)](https://profitpilotio.vercel.app/)

<br/>

**[🌐 Launch Official Web App](https://profitpilotio.vercel.app/)** • **[📖 About the Creator](https://profitpilotio.vercel.app/about)** • **[💬 Contact Support](https://profitpilotio.vercel.app/contact)** • **[📜 Privacy Policy](https://profitpilotio.vercel.app/privacy)**

---

</div>

## 📌 Overview

**ProfitPilot** is a production-grade, AI-powered retail management platform designed specifically for India's 63+ million Micro, Small, and Medium Enterprises (MSMEs), Kirana stores, and independent retailers. Built by **[Bhvya Vaish](https://www.linkedin.com/in/bhvya-vaish/)**, it eliminates the friction of complex ERP software and costly accountants by unifying **inventory forecasting, GST billing, tax estimation, and business health analytics** into an intuitive, zero-overhead cloud workspace.

ProfitPilot bridges the gap between traditional retail operations and state-of-the-art AI:
- 🇮🇳 **Built for the Indian Retail Ecosystem:** Native support for CGST/SGST/IGST tax rates, Section 44AD presumptive taxation, Composition Scheme eligibility, and major Indian festival demand cycles.
- ⚡ **Always-On Serverless Architecture:** Powered by **Google Cloud Firestore** and **Vercel Serverless Python** — zero sleep downtime, zero cold-start database timeouts, and instant multi-region failover.
- 🗣️ **Bilingual AI Intelligence:** Natural conversation in Hindi, Hinglish, and English for immediate operational decisions.

---

## 🌟 Key Features

### 1. 🎯 AI Control Center & Business Health
- **Composite Business Health Index (0–100):** Real-time weighted evaluation of stock turnover, dead inventory ratio, and weekly revenue trends.
- **Priority Action Engine:** Actionable, prioritized recommendations (e.g., *"Reorder Atta 10kg — stock runs out in 2 days"*, *"High dead stock in Electronics"*).
- **Festival & Holiday Demand Surge:** Algorithmic forecasting tied to major Indian festivals (*Diwali, Holi, Eid, Raksha Bandhan, Ganesh Chaturthi, Navratri, etc.*) to preempt stockouts.

### 2. 📦 Smart Inventory & Rolling Demand Forecasting
- **Dynamic Restock Thresholds:** Automatically recalculates safety buffers using rolling 7-day sales velocity rather than static guesswork.
- **Stock Status Segmentation:** Real-time filtering across `In Stock`, `Low Stock`, and `Out of Stock`.
- **Bulk CSV Data Onboarding:** Drag-and-drop CSV importer to ingest thousands of SKUs in seconds with automatic schema validation.
- **Dead Capital Detection:** Flags products with zero movement over 30/60/90 days to free up locked operational capital.

### 3. 🧾 Fast GST Invoicing & Instant Stock Deductions
- **Rapid Bill Creation:** Search products with instant autocomplete, configure quantities, and calculate final totals in real time.
- **Auto GST Rate Splitting:** Automatic breakdown of 0%, 5%, 12%, 18%, and 28% tax slabs into CGST, SGST, and IGST.
- **Printable Invoices:** Clean, standardized invoice output formatted for both thermal POS printers and standard A4 printing.
- **Atomic Stock Decrements:** Transactions synchronously deduct inventory quantities in Cloud Firestore upon bill completion.

### 4. 📊 Analytics & Sales Velocity Dashboard
- **Revenue Trajectory:** Daily, weekly, and monthly gross revenue and net profit trends powered by Chart.js.
- **Category Profitability Matrix:** Visualizes which departments generate the highest margins vs. volume.
- **Top Movers & Fast Sellers:** Identifies your core revenue drivers to optimize shelf-space allocation.

### 5. ⚖️ Indian Tax & Compliance Simulator
- **Section 44AD Presumptive Taxation:** Computes taxable income at 6% (digital/bank receipts) and 8% (cash receipts) for eligible small businesses.
- **New vs. Old Income Tax Regime (FY 2025–26):** Side-by-side tax liability estimator incorporating standard deductions, rebate under Section 87A, and progressive tax slabs.
- **GST Composition Scheme Checker:** Verifies threshold eligibility (₹1.5 Crore annual turnover) and calculates 1% flat turnover tax.

### 6. 🤖 Bilingual AI Business Assistant
- **Conversational Decision Support:** Ask queries like *"Aaj ki sales kitni hui?"*, *"Which items should I restock before Diwali?"*, or *"Explain the benefits of Section 44AD"*.
- **Context-Aware Responses:** Securely injects live catalog metrics and recent sales data into **Google Gemini AI** prompts for hyper-specific store insights.

---

## 🏗️ Architecture & Technology Stack

```mermaid
flowchart TD
    Client["Client / PWA Browser (Desktop & Mobile)"] -->|HTTPS / WSS| CDN["Vercel Edge Network & CDN"]
    CDN -->|Static Assets & HTML| Frontend["Vanilla ES6+ / Glassmorphic CSS / Chart.js"]
    CDN -->|API Requests| Serverless["Vercel Serverless Python (Flask REST API)"]
    
    Serverless -->|Auth Middleware| FirebaseAuth["Firebase Authentication (OAuth & JWT)"]
    Serverless -->|CRUD & Aggregations| Firestore["Google Cloud Firestore (NoSQL)"]
    Serverless -->|AI Prompts| Gemini["Google Gemini AI (1.5 Flash)"]
    Serverless -->|Holiday Engine| HolidayCache["15-Min TTL In-Memory Festival Cache"]
```

| Layer | Technologies & Services |
| :--- | :--- |
| **Frontend UI** | HTML5, Modern CSS3 (Custom Properties & Glassmorphic Design), Vanilla JavaScript (ES6+), Chart.js |
| **PWA Capabilities** | Service Worker (`sw.js`), Web App Manifest (`manifest.json`), Offline App Shell Caching |
| **Backend API** | Python 3.10+, Flask RESTful API, WSGI Serverless Gateway |
| **Cloud Database** | Google Cloud Firestore (Distributed NoSQL, Multi-Region) |
| **Authentication** | Firebase Authentication (Email/Password, Google OAuth Popup & Redirect) |
| **AI Intelligence** | Google Gemini Generative AI (google-generativeai SDK) |
| **Hosting & CI/CD** | Vercel Serverless Functions & Global Edge Network |

---

## 🔒 Security & Quality Guardrails

ProfitPilot adheres to strict production security and privacy standards:
- **Comprehensive Content Security Policy (CSP):** Enforces strict script-src, frame-src, and connect-src policies restricting untrusted network connections.
- **Cross-Origin-Opener-Policy (COOP):** Configured with `same-origin-allow-popups` to enable secure Google OAuth popups without window isolation failures.
- **HSTS Preload Protection:** Enforced `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` for full HTTPS enforcement.
- **Anti-Clickjacking:** Protected with `X-Frame-Options: DENY` and `frame-ancestors 'none'`.
- **Multi-Tenant Data Isolation:** User collections in Cloud Firestore are partitioned under `users/{uid}/` roots and guarded by server-side Firebase Admin cryptographic token validation.
- **Responsible Disclosure:** Security contact and policies published at [/.well-known/security.txt](https://profitpilotio.vercel.app/.well-known/security.txt).

---

## 📂 Repository Directory Layout

```text
ProfitPilot/
├── api/
│   └── index.py                     # Vercel Serverless WSGI entry-point
├── backend/                         # Flask REST API & Core Intelligence
│   ├── routes/
│   │   ├── auth_routes.py           # User session & profile management
│   │   ├── inventory_routes.py      # CRUD, low-stock triggers, CSV parser
│   │   ├── billing_routes.py        # Invoice generation & stock decrements
│   │   ├── dashboard_routes.py      # Aggregated sales & margin analytics
│   │   ├── tax_routes.py            # Section 44AD, GST & regime comparison
│   │   ├── chatbot_routes.py        # Gemini AI prompt orchestration
│   │   └── home_routes.py           # Business health score & priority alerts
│   ├── services/
│   │   ├── ai_service.py            # Google Gemini AI interface
│   │   ├── festival_service.py      # Indian holiday & festival demand engine
│   │   └── csv_service.py           # High-speed product catalog ingestion
│   ├── auth_middleware.py           # Cryptographic Firebase JWT verifier
│   ├── firestore_db.py              # Firestore multi-tenant data access layer
│   └── config.py                    # GST tax slabs, festival maps, and presets
├── frontend/                        # Client-Side Application
│   ├── css/                         # Base typography, components, and layout
│   ├── js/                          # Controllers, auth guards, and UI logic
│   ├── img/                         # Application branding and visual assets
│   ├── .well-known/security.txt     # RFC 9116 security disclosure standard
│   ├── AGENTS.md                    # AI crawler & LLM indexation guidance
│   ├── llms.txt                     # Compact site summary for AI search engines
│   ├── robots.txt                   # Search crawler directives
│   ├── sitemap.xml                  # Canonical XML sitemap
│   ├── manifest.json                # PWA installation manifest
│   ├── sw.js                        # Service worker for offline shell caching
│   └── *.html                       # Accessible, responsive interface views
├── vercel.json                      # Edge headers, routing rules, and 404 handler
├── requirements.txt                 # Backend Python dependencies
└── README.md                        # Documentation and project overview
```

---

## 🛠️ Local Development Setup

### Prerequisites
- **Python 3.10** or higher
- **Node.js** (Optional, for lightweight local HTTP testing)
- A **Google Firebase Project** with **Cloud Firestore** and **Firebase Authentication** enabled.

### 1. Clone the Repository
```bash
git clone https://github.com/BhvyaVaish/ProfitPilot.git
cd ProfitPilot
```

### 2. Configure Python Virtual Environment
```bash
# Windows
python -m venv .venv
.\.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Variables Configuration
Create a `.env` file in the project root:
```bash
cp .env.example .env
```

Populate `.env` with your Firebase & Google Cloud credentials:
```env
# Flask
FLASK_ENV=development
SECRET_KEY=your-local-secret-key

# Firebase Client (Public)
FIREBASE_API_KEY=your-firebase-api-key
FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
FIREBASE_MESSAGING_SENDER_ID=your-sender-id
FIREBASE_APP_ID=your-app-id

# Firebase Admin SDK (Private)
# Place your service account JSON in backend/firebase-service-account.json
# OR provide base64 / direct JSON in FIREBASE_SERVICE_ACCOUNT_JSON
FIREBASE_SERVICE_ACCOUNT_PATH=backend/firebase-service-account.json

# Google Gemini AI
GEMINI_API_KEY=your-gemini-api-key
```

### 4. Run the Development Server
```bash
python backend/app.py
```
Open **`http://localhost:5000`** in your browser.

---

## 🚢 Production Deployment (Vercel)

ProfitPilot is natively architected for **zero-maintenance deployment on Vercel**:

1. Fork or push this repository to your GitHub account.
2. In the [Vercel Dashboard](https://vercel.com), click **Add New Project** and select `ProfitPilot`.
3. In **Project Settings** → **Environment Variables**, mirror the keys defined in `.env`:
   - `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_PROJECT_ID`, etc.
   - `FIREBASE_SERVICE_ACCOUNT_JSON` *(Paste raw contents of your Firebase service account JSON)*
   - `GEMINI_API_KEY`
4. Deploy! Vercel will build the Python serverless API and serve the static PWA at your production URL.

---

## 🤖 AI Crawler & Machine Readability

ProfitPilot is fully indexed for AI-assisted search and Autonomous Agents:
- **`llms.txt`**: Machine-friendly operational summary accessible at [`/llms.txt`](https://profitpilotio.vercel.app/llms.txt).
- **`AGENTS.md`**: Specialized guidelines for agentic crawlers accessible at [`/AGENTS.md`](https://profitpilotio.vercel.app/AGENTS.md).
- **Schema.org JSON-LD**: Embedded on 100% of pages covering `Person`, `WebApplication`, `ProfilePage`, and `ContactPage`.

---

## 👤 Author & Maintainer

**Bhvya Vaish**  
*Full-Stack Software & AI Engineer*

- **🌐 Live Platform:** [https://profitpilotio.vercel.app/](https://profitpilotio.vercel.app/)
- **💼 LinkedIn:** [linkedin.com/in/bhvya-vaish](https://www.linkedin.com/in/bhvya-vaish/)
- **🐙 GitHub:** [github.com/bhvyavaish](https://github.com/bhvyavaish)
- **📫 Email:** [bhvya.vaish@gmail.com](mailto:bhvya.vaish@gmail.com)

---

## 📄 License

This project is open source and available under the MIT License.
