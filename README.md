# ReDi 2.0 - AI-Agentic Regulatory Integrity Platform

An advanced, multi-agent AI framework and dashboard designed to automate regulatory compliance tracking, data sovereignty assurance, and RBI (Reserve Bank of India) mandate enforcement for Enterprise organizations (e.g., PayPal India). 

ReDi automatically sweeps real-time Supabase transactions, merchant ledgers, and infrastructural metrics against a localized `policy_rulebook.json`. If a breach is detected, it calculates an Integrity Penalty, prescribes a mandatory regulatory action, and auto-drafts the exact legal compliance report required by authorities.

## 🚀 Key Features
- **Live Rulebook Engine**: Parses over 200 micro-rules (KYC, AML, Tech limits, Data Sovereignty) continuously against a live PostgreSQL database structure.
- **Dynamic "War Room" Dashboard**: High-fidelity React (Next.js) Enterprise portal displaying the organization's Global Integrity Pulse dynamically fed by WebSocket streams.
- **Auto-Drafted Incident Reporting**: ReDi's Action Agent maps raw anomaly tables directly into RBI/FIU standard narrative structures ready for direct nodal submission.
- **Predictive Breach Detection**: Automatically forecasts future failures such as impending 2FA protocol expirations and SLA Net-Worth drop-offs before they breach regulations.

## 🧰 Technology Stack
- **Frontend Core**: React 18, Next.js 14, TypeScript, TailwindCSS
- **Backend Core**: Python 3.12, FastAPI, Uvicorn, Websockets
- **Database / Stream**: Supabase (PostgreSQL)
- **AI Agents**: LangChain, Google Gemini-1.5-Flash

---

## 💻 Getting Started

### 1. Database Setup
Ensure your Supabase project contains the tracking schemas:
- `merchants` (Requires: `kyc_status`, `onboarding_date`, `bank_account_hash`)
- `transactions` (Requires: `latency_ms`, `server_location`, `amount_inr`, `purpose_code`, `auth_factors`)
- `escrow_ledger` (Requires: `fund_type`, `account_label`)
- `infrastructure` (Requires: `current_net_worth_inr`, `rto_hours`)

### 2. Backend Initialization (Python)
1. Navigate to the `backend` directory.
2. Initialize and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: .\venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` block containing your variables:
   - `SUPABASE_URL` 
   - `SUPABASE_KEY`
   - `GEMINI_API_KEY`
5. Run the web socket server:
   ```bash
   uvicorn main:app --reload --port 8000
   ```

### 3. Frontend Initialization (Next.js)
1. Navigate into the `frontend` folder.
2. Install NodeJS libraries:
   ```bash
   npm install
   ```
3. Launch the development server:
   ```bash
   npm run dev
   ```
4. Navigate to `http://localhost:3000/` and utilize the "Authenticate SSO" entry point to view the live portal.

---
**Maintained by Harini Annasrinivasan (PayPal ReDi Team)**
