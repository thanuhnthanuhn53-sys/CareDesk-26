# CareDesk Live — AI Hospital Receptionist & Clinical Triage

Full-stack multilingual hospital OPD voice receptionist, clinical red-flag triage escalation console, WhatsApp no-show recovery engine, and 50-scenario safety evaluation suite.

## Quick Start (Works Immediately — No API Key Required)

> Requires **Node.js (LTS)**. On Windows PowerShell, use `npm.cmd` instead of `npm`.

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Start the app:**
   ```bash
   npm run dev
   ```
3. **Open in Google Chrome:**  
   `http://localhost:3000` *(use `localhost`, not `0.0.0.0`, so microphone access works)*.

Without an API key, CareDesk Live runs in its **built-in demo fallback mode** (full deterministic red-flag/injection guardrails, multilingual booking & slot tools, WhatsApp confirmation cards, and safety evals).

## Patient Accounts

The patient portal uses Firebase email/password accounts and allows sign-in immediately without an email verification step. The Firebase web app must have **Email/Password** enabled; **Google** sign-in is enabled for staff access, and `localhost` must be an authorised domain. Passwords are managed by Firebase Authentication and are never stored by CareDesk Live. Without email verification, an entered email address is not proof of ownership.

Phone numbers remain callback details; they are not accepted as sign-in credentials and cannot unlock existing phone-only patient records without phone OTP verification. Existing patient profiles are not automatically attached to email accounts. A patient's first authenticated call creates and links a profile to that Firebase account; legacy profiles require a hospital-side identity review before linking.

For PostgreSQL deployments, apply the schema update after setting the SQL environment variables:
```bash
npm run db:push
```
Local demo mode keeps the account-to-profile link in memory and resets it when the server restarts.

## Enable Live Gemini AI (Optional)

1. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
2. Copy `.env.example` to `.env` and add your key:
   ```env
   GEMINI_API_KEY="your_api_key_here"
   ```
3. Restart `npm run dev`. CareDesk Live automatically switches to live Gemini responses and function calling.

## Architecture
- **Frontend (`src/`)**: React 19 + TypeScript + Tailwind CSS v4 + Lucide icons, connected to a real-time Server-Sent Events (`/api/stream`) bus.
- **Backend (`server.ts`, `server/`)**: Node.js + Express server on port 3000 with:
  - **Deterministic Guardrail (`server/guardrails.ts`)**: Sub-50ms red-flag (chest pain, dyspnea, stroke, crisis) and prompt-injection pre-screener paired with approved SOP retrieval.
  - **Gemini Function Calling + Fallback (`server/geminiService.ts`)**: Uses `@google/genai` when `GEMINI_API_KEY` is set, executing hospital scheduling tools (`verify_patient_uhid`, `check_opd_availability`, `book_appointment_and_dispatch_whatsapp`, `trigger_emergency_handoff`), and seamlessly falls back to the local demo engine when offline or without a key.
  - **Store (`server/store.ts`)**: PostgreSQL persistence with atomic slot locking and SSE broadcasting when `SQL_HOST` and `SQL_DB_NAME` are configured. For local demos without SQL settings, CareDesk Live starts with in-memory seed data; changes are cleared when the server restarts.
