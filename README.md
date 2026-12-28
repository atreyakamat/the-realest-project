# EstateFlow CRM

EstateFlow CRM is a production-ready, mobile-first real estate CRM for lead intake, instant call bridging, property sharing, follow-ups, attendance, social planning, and reporting.

## Quick Start

1. Install dependencies with `npm install`.
2. Create `.env.local` with the variables listed under Environment.
3. Run the schema in `db/migrations/001_init.sql`, then load sample data with `npm run db:seed`.
4. Start the app with `npm run dev`.

## Documentation

The project docs live in `docs/reference.md` and point to the product, design, tech stack, and deployment guides.

## Core Modules

- Lead management with webhook intake and timeline history.
- Twilio voice bridge automation with dry-run support.
- Property inventory, galleries, and one-click sharing.
- Follow-ups, attendance, social planning, and reports.
- Supabase Auth, roles, and organization-scoped data access.

## Environment

| Service | Variables |
|---|---|
| App | `NEXT_PUBLIC_APP_URL`, `DEFAULT_ORGANIZATION_ID`, `MANAGER_EMAIL`, `DRY_RUN` |
| Supabase | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` |
| Database | `DATABASE_URL` |
| Twilio | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`, `TWILIO_WHATSAPP_NUMBER` |
| Resend | `RESEND_API_KEY` |
| Optional | `OPENAI_API_KEY`, `META_VERIFY_TOKEN`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_SHEETS_WEBHOOK_URL`, `SLACK_WEBHOOK_URL`, `VAPID_PRIVATE_KEY`, `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_SUBJECT` |

 Secrets should live in environment variables or Supabase secret storage, not in client-side code.

## Helpful Commands

- `npm run dev` to run the app locally.
- `npm run build` to verify the production build.
- `npm run db:seed` to apply the schema and seed data with a local Postgres connection.
