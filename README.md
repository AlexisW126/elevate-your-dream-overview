# Elevate Your Dream

**Live Platform:** [elevateyourdream.com](https://elevateyourdream.com)  
*Note: Source code is kept in a private repository as a live commercial SaaS product. Happy to provide a live walkthrough or temporary repository access during the interview process.*

## Overview

Elevate Your Dream is a full-stack, all-in-one B2B business intelligence SaaS platform designed for founders, consultants, and agencies. It brings AI-powered market research, grant and RFP discovery, B2B lead intelligence, licensing and compliance tracking, competitor monitoring, financial modeling, outreach CRM, and a Brand Kit Studio together in one private workspace.

 ## Screenshots
 <img width="1440" height="900" alt="01-hero" src="https://github.com/user-attachments/assets/b4192b94-d5cc-4df0-a646-5779a6480f57" />
 <img width="1440" height="900" alt="02-workflows" src="https://github.com/user-attachments/assets/6c94a81c-a262-4b6d-8f62-6a93605a90ea" />
<img width="1440" height="900" alt="03-brand-studio" src="https://github.com/user-attachments/assets/b2c648a2-eb81-4434-ac12-e284f3f31f37" />
<img width="1440" height="900" alt="04-naics-credit" src="https://github.com/user-attachments/assets/ccc110f0-7f08-491c-9c73-0c5f706f6412" />
<img width="1440" height="1080" alt="05-pricing" src="https://github.com/user-attachments/assets/8c2c1854-b083-48f7-be54-b1dd26e34b2d" />






## Key Features

- **AI Research & Reports** — Market, competitor, business, and industry briefs with structured findings and PDF export.
- **Grant Intelligence & RFP Finder** — Discover federal, state, local, nonprofit, and private funding/contract opportunities and manage deadlines.
- **B2B Lead Intelligence & Outreach CRM** — Fast industry, location, and category autocomplete with scored prospect discovery, pipeline stages, CSV export, and tailored outreach drafts.
- **Licensing & Compliance Tracker** — Generate jurisdiction-specific licensing, permit, tax, and insurance checklists by industry and location.
- **Financial & Startup Cost Modeler** — Model startup capital, unit economics, break-even volume, and 12-month cash runway with interactive charts and CSV export.
- **Brand Kit Studio** — Generate brand messaging, color palettes, font pairings, vector SVG logos, mockups, and downloadable Brand Book PDFs.
- **Free Business Launch Tools** — NAICS Code Finder, underwriting risk guide, downloadable Business Credit Template, and a 50-state + D.C. startup guide.
- **Agency Client Workspaces** — Manage multiple client brands with white-label PDF exports.
- **Subscriptions & Email Automation** — Four plan tiers with 7-day free trials, Stripe Checkout, automatic state sales tax, self-serve billing portal, webhook sync, and Resend transactional/marketing emails with one-click unsubscribe.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Recharts, Lucide Icons, Motion, jsPDF
- **Backend:** Express, TypeScript, Zod validation
- **Database:** PostgreSQL with Drizzle ORM
- **Authentication:** Firebase Authentication + Firebase Admin server-side token verification
- **AI:** Google Gemini (`@google/genai`)
- **Payments & Billing:** Stripe (Checkout, Billing Portal, automatic tax, webhooks)
- **Email:** Resend API
- **Infrastructure:** Cloud Run, Cloudflare DNS

## Architecture & Security Highlights

- Isolated per-user workspaces backed by server-verified authentication tokens and parameterized Drizzle ORM queries.
- All API keys, admin allowlists, and business configuration are stored strictly in server-side environment variables and never committed to source control.
- Built-in full user data export and permanent account deletion.
