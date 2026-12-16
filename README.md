# Sanjeevani — Emergency Health Infrastructure & Multi-Portal Healthcare Platform

Sanjeevani is a unified healthcare, emergency response, and care-coordination platform built with React, TypeScript, Vite, Tailwind CSS, and Supabase. It connects **Patients**, **Hospitals**, **Pharmacies**, **NGOs**, and **Platform Administrators** around real-time emergency triage, public QR medical IDs, telemedicine, recovery tracking, and medicine reminders.

---

## Core Portals & Implemented Features

### 1. Public & Emergency QR Access
- **Landing & Unified Authentication**: Role-based login and registration flows for patients, hospitals, pharmacies, and NGOs, plus an admin login modal.
- **Public Emergency QR Profile (`/qr/:patientId`)**: Scannable emergency profile exposing critical patient details for first responders without requiring login.

### 2. Patient Portal (`/patient/dashboard`)
- **Health Overview & Medical Records**: View patient summary, uploaded reports, and clinical records (`records`, `reports`).
- **Doctor Discovery & Appointments**: Search doctors (`find`) and manage consultations (`appointments`), including Agora-powered video telemedicine.
- **Emergency SOS & AI Triage**: Trigger SOS alerts (`emergency`), access Gemini AI triage support, and record emergency evidence.
- **Pharmacy Discovery (`pharmacy`)**: Locate nearby pharmacies using Leaflet maps and coordinate prescriptions/orders.
- **Blood Network (`blood-network`)**: View and coordinate blood donor/request availability.
- **AI Fitness & Recovery (`fitness`)**: Personalized recovery/fitness plans generated via Supabase Edge Function (`generate-fitness-plan`), interactive activity playback, daily tracking, and streak progress charts.
- **Pregnancy Care (`pregnancy`)**: Prenatal plan generation and tracking powered by Gemini AI.
- **Account & Biometrics (`settings`)**: Manage profile, face-recognition verification (`face-api.js`), and multilingual preferences.

### 3. Hospital Portal (`/hospital/dashboard`)
- **Operations Dashboard & Analytics**: Live operational overview (`HospitalOverview`), general analytics (`analytics`), and prescription analytics (`prescriptions/analytics`).
- **Patient Management & Admission**: Patient directory (`patients`), QR/face admission flows, and doctor fitness oversight.
- **Emergency SOS Queue (`emergency`)**: Monitor and respond to incoming patient SOS alerts in real time.
- **Clinical & Resource Management**:
  - Appointments (`appointments`) & Prescriptions (`prescriptions`) with PDF generation (`jsPDF`)
  - Bed capacity management (`beds`)
  - Staff roster (`staff`) & Pharmacy/supply inventory (`inventory`)
  - Billing (`billing`), Documents (`documents`), Blood Network (`blood-network`), and Settings (`settings`)
- **Approval States**: Dedicated pending (`/hospital/pending`) and rejected (`/hospital/rejected`) views gated by admin review.

### 4. Pharmacy Portal (`/pharma/dashboard`)
- **Dashboard & Financial Operations**: Pharmacy overview, revenue tracking (`revenue`), settlement statements (`statements`), bank details (`bank`), and onboarding agreement (`agreement`).
- **Planned / Placeholder Sections**: Routes exist for `prescriptions`, `orders`, and `settings` (`src/App.tsx`).

### 5. NGO Portal (`/ngo/dashboard`)
- **Sponsorship & Patient Support**: NGO registration (`/ngo/register`), NGO overview, and sponsored patients management (`patients`).

### 6. Platform Admin Portal (`/admin`)
- **Governance & Monitoring**: Admin overview (`dashboard`), hospital onboarding approvals/rejections (`hospitals`), patient oversight (`patients`), activity logs (`logs`), and admin settings (`settings`).

---

## Tech Stack & Integrations

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, TypeScript, Vite (SWC), Tailwind CSS, shadcn/ui (Radix UI), Lucide Icons |
| **Routing & State** | React Router v6, TanStack React Query |
| **Backend & Database** | Supabase (PostgreSQL, Auth, Realtime, Migrations, Deno Edge Functions) |
| **AI Services** | Google Gemini (`@google/generative-ai`, `@google/genai`) — `gemini-2.5-flash` (client) & `gemini-2.0-flash` (Edge Function) |
| **Telemedicine** | Agora RTC (`agora-rtc-react`, `agora-rtc-sdk-ng`) |
| **Maps, Charts & PDFs** | Leaflet / React Leaflet, Recharts, jsPDF & jspdf-autotable |
| **Biometrics & QR** | `face-api.js` (models in `public/models/`), `html5-qrcode`, `qrcode.react` |
| **Internationalization** | `i18next`, `react-i18next` (resources: `en`, `hi`, `gu`, `mr`, `raj`; UI switcher: `en`, `hi`, `gu`, `mr`) |
| **Reminders Daemon** | Node.js, `node-cron`, Twilio WhatsApp (`reminderService.js`) |
| **Mobile Wrapper** | Capacitor (`capacitor.config.ts`, `com.sanjeevani.app`) |

---

## Project Structure

```text
Sanjeevani_4-Bits/
├── public/
│   ├── models/                 # face-api.js face detection, landmark & recognition weights
│   ├── manifest.json           # PWA manifest
│   └── sanjeevani-logo.png
├── src/
│   ├── assets/                 # Static assets
│   ├── components/             # Feature & UI components (telemedicine, landing, common, ui, etc.)
│   ├── contexts/               # React contexts (LanguageContext, etc.)
│   ├── hooks/                  # Custom hooks
│   ├── integrations/supabase/  # Supabase client & types
│   ├── lib/                    # Shared utilities
│   ├── locales/                # i18n translation files
│   ├── pages/                  # Route pages grouped by role (patient, hospital, pharma, ngo, admin)
│   ├── services/               # Service modules (e.g. geminiService.ts)
│   ├── test/                   # Vitest test suite
│   ├── types/                  # TypeScript types
│   ├── utils/                  # Helpers including pdfReports.ts
│   ├── App.tsx                 # Main router and portal routes
│   ├── i18n.ts                 # i18next setup
│   └── main.tsx                # App entry point
├── supabase/
│   ├── config.toml             # Supabase project & Edge Function configuration
│   ├── functions/
│   │   ├── create-auth-user/   # Auth user creation Edge Function
│   │   └── generate-fitness-plan/ # Gemini-powered fitness plan generator Edge Function
│   └── migrations/             # Timestamped SQL database migrations
├── reminderService.js          # Cron service sending WhatsApp medication reminders via Twilio
├── capacitor.config.ts         # Capacitor configuration (webDir: dist)
├── netlify.toml                # Netlify build & SPA redirect rules
├── vercel.json                 # Vercel SPA rewrite rules
├── vite.config.ts              # Vite config (port 8080, @ -> ./src)
└── package.json                # Dependencies & npm scripts
```

---

## Environment Variables

Create a `.env` file in the project root (never commit secrets to version control):

### Frontend (`.env`)
```env
VITE_SUPABASE_PROJECT_ID=
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_GEMINI_API_KEY=
VITE_AGORA_APP_ID=
```

### Supabase Edge Functions (`generate-fitness-plan`)
Configure these secrets in your Supabase project:
- `GEMINI_API_KEY`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

### Medication Reminder Service (`reminderService.js`)
Required when running `npm run reminders`:
- `SUPABASE_SERVICE_ROLE_KEY`
- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`

---

## Getting Started

### Prerequisites
- Node.js 20+ and npm

### Install & Run Development Server
```bash
npm install
npm run dev
```
The app runs at `http://localhost:8080`.

### Available Scripts
| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite development server on port `8080` |
| `npm run build` | Build production bundle into `dist/` |
| `npm run build:dev` | Build bundle using development mode |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |
| `npm run test` | Run Vitest unit tests once (`vitest run`) |
| `npm run test:watch` | Run Vitest in watch mode |
| `npm run reminders` | Start `reminderService.js` cron job for WhatsApp medication reminders |

---

## Deployment

- **Netlify**: Configured via `netlify.toml` (`npm run build`, publishes `dist/`, Node 20, SPA fallback to `/index.html`).
- **Vercel**: Configured via `vercel.json` (rewrites all routes to `/index.html`).
- **Mobile (Capacitor)**: Configured via `capacitor.config.ts` (`appId: "com.sanjeevani.app"`, `webDir: "dist"`).
