# Epaphroditus Farm — Livestock Farm Management System

Epaphroditus Farm is a web-based livestock farm management and marketplace application. It brings herd inventory, animal production and health records, farm operating costs, financial summaries, and public livestock listings into one interface. Supabase provides authentication, data, and media storage, while an AI advisor offers farm and agricultural guidance.

## Key features

- **Herd inventory:** Create, edit, view, and delete livestock records with animal name, breed, age, status, location, daily milk yield, asking price, description, and photos or video.
- **Per-animal production and health records:** Log milk by date and milking session, and record health events, descriptions, dates, and costs.
- **Farm management dashboard:** Review herd yield, average production, animal asset value, realized sales, recent records, top performers, and production trends.
- **Expenses and farm settings:** Record categorized operating expenses (including feed) and configure the default milk price used in revenue calculations.
- **Financial summaries and PDF reports:** Review revenue, expenses, and net totals; filter records by animal and month; and download a monthly PDF report.
- **Public livestock marketplace:** Browse available livestock, view listing details and media, and contact sellers through WhatsApp.
- **Email and password authentication:** Sign up and log in with Supabase Auth. Dashboard and records routes are restricted to authenticated users; the application does not implement separate user roles.
- **AI farm advisor:** Ask livestock, crop, and farm-business questions through a Gemini-backed API route. Signed-in chat history is stored in Supabase.
- **Installable web app:** PWA support provides an install prompt in supported browsers.

## Tech stack

| Area | Technologies |
| --- | --- |
| Language | TypeScript, JavaScript, CSS |
| Web framework and UI | Next.js 16 App Router, React 19 |
| Styling | Tailwind CSS 4, PostCSS |
| Authentication, database, and storage | Supabase (`@supabase/ssr`, `@supabase/supabase-js`) |
| AI | Google Gemini through `@google/generative-ai`; `@google/genai` is also present in the dependencies and used by the standalone API probe |
| Charts and reporting | Recharts, jsPDF, jsPDF-AutoTable |
| Icons and PWA | Lucide React, `next-pwa` |
| Development tools | TypeScript, ESLint, `eslint-config-next` |

Dependency versions are maintained in [`package.json`](./package.json) and [`package-lock.json`](./package-lock.json).

## System architecture and data flow

```text
┌───────────────────────────────────────────────┐
│ Browser: Next.js / React application           │
│ Inventory, records, dashboard, market, chat    │
└──────────────┬──────────────────┬─────────────┘
               │                  │
  Supabase SSR/browser clients    │ POST /api/chat
  Auth, database, and storage     │
               │                  ▼
               │        ┌──────────────────────┐
               │        │ Next.js route handler│
               │        │ Google Gemini API    │
               │        └──────────────────────┘
               ▼
┌───────────────────────────────┐
│ Supabase                      │
│ PostgreSQL · Auth · Storage   │
└───────────────────────────────┘
```

The client uses Supabase browser clients for authentication and farm data, and Supabase Storage for listing media. The public marketplace also reads available listings from Supabase in a Next.js server-rendered route. Next.js middleware/proxy session handling refreshes Supabase cookies and redirects unauthenticated visitors away from `/dashboard` and `/records`. The `/api/chat` route calls Gemini using a server-side API key; the chat interface reads and writes conversation history in Supabase.

The app uses the Supabase anon key, not a service-role key. Configure Supabase Row Level Security and storage policies for the data access patterns in the application before exposing a deployment.

## Project structure

```text
app/
  api/chat/route.ts       Gemini-backed chat endpoint
  auth/, login/           Account registration and login
  dashboard/              Inventory, management, and settings views
  market/                 Public livestock marketplace
  records/                Filtered records and PDF report
  chat/                   AI advisor page
  page.tsx                Home page
components/               Dashboard, livestock form, chat, and modal UI
src/
  components/             Navigation, animal details, and market cards
  lib/                    Supabase clients and session handling
  types/                  Shared TypeScript types
  proxy.ts                Supabase session proxy integration
supabase/
  chat_history.sql        Chat-history table, indexes, and RLS policies
public/                   PWA manifest and app icons
```

Root configuration includes the Next.js, TypeScript, Tailwind/PostCSS, and ESLint settings. The root also contains utility scripts such as `test-api.js` (a Gemini API probe) and `delete-neema.mjs` (a one-off livestock deletion script); review scripts before running them.

## Local setup and installation

### Prerequisites

- Node.js 20.9.0 or later and npm.
- A Supabase project.
- A Google AI API key if you want to use the AI advisor.

### 1. Clone and install

```bash
git clone https://github.com/brandonkimathi54-prog/livestock-farm.git
cd livestock-farm
npm ci
```

### 2. Configure environment variables

Copy the tracked placeholder template to the local environment file:

```powershell
Copy-Item .env.example .env.local
```

On macOS or Linux, use `cp .env.example .env.local`. Replace the placeholders in `.env.local` with credentials from your own services:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
GOOGLE_API_KEY=your-google-ai-api-key
```

`NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are required for Supabase-backed features. `GOOGLE_API_KEY` is required for the AI advisor. The `.env.example` values are illustrative placeholders, not working credentials. Keep real credentials in `.env.local` or your deployment provider's secret settings; never put service-role keys or private API keys in `NEXT_PUBLIC_*` variables.

### 3. Prepare Supabase

1. Enable email/password authentication in your Supabase project.
2. Provide the application database tables and columns expected by the code. These include `livestock`, `milk_records`, `health_records`, `medical_records`, `expense_records`, `expenses`, `financials`, `farm_settings`, `market_listings`, and `chat_history`.
3. Configure Row Level Security so authenticated users can access only their own farm data, and allow the public marketplace to read the intended available listings.
4. Create a `livestock-images` Storage bucket and configure suitable upload and public-read policies for listing media.
5. To persist advisor conversations, run [`supabase/chat_history.sql`](./supabase/chat_history.sql) in the Supabase SQL Editor. It creates the `chat_history` table, indexes, and user-scoped RLS policies.

**Schema note:** The repository currently includes SQL only for `chat_history`; it does not include a complete schema or migration for the livestock and farm-record tables listed above. Those tables and their policies must be provisioned in Supabase before the corresponding features can work. Match their columns to the data read and written in the application.

### 4. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Available package scripts:

```bash
npm run dev    # Start the development server
npm run build  # Create a production build
npm run start  # Serve the production build
npm run lint   # Run ESLint
```

## Security and environment files

`.gitignore` ignores `.env*` files and explicitly allows only the safe `.env.example` template to be committed. Local environment files such as `.env.local` should never be committed. Apply strict Supabase RLS and Storage policies; the browser application uses the public anon key and depends on those backend policies to enforce access boundaries.
