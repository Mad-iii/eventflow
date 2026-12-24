# EventFlow

> Sell event tickets online: customers choose seats and pay, tickets arrive by email with a QR code, and staff scan them at the door.

![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black) ![Express](https://img.shields.io/badge/API-Express-000000?logo=express&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Features

- Public site with events, seat categories, checkout, a portfolio and meeting booking
- Card payments through Lemon Squeezy, confirmed by a signed webhook
- PDF tickets with a QR code for each seat, sent by email
- Admin panel for events, seat categories, purchases and portfolio items
- Door scanner that refuses unknown tickets and tickets already used
- Daily reminder job for upcoming events

## Architecture

```mermaid
flowchart LR
    C[client<br/>public site] --> S[server<br/>Express API]
    A[admin<br/>panel and scanner] --> S
    S --> DB[(Supabase)]
    S <--> L[Lemon Squeezy]
    S --> M[Email with PDF tickets]
```

## From checkout to the door

```mermaid
sequenceDiagram
    participant B as Buyer
    participant S as Server
    participant L as Lemon Squeezy
    participant D as Door staff
    B->>S: Choose seats and check out
    S->>L: Create checkout
    B->>L: Pay
    L->>S: Signed webhook, order paid
    S->>S: Mark purchase complete, update sold seats
    S->>B: Email PDF tickets with QR codes
    D->>S: Scan QR code
    S-->>D: Valid, already used, or not recognised
```

## Project structure

```
client/               public site (React, Vite, Tailwind)
admin/                admin panel and QR scanner (React, Vite)
server/               Express API, ticket PDFs, emails, reminders
supabase_schema.sql   database tables
```

## Getting started

Run `supabase_schema.sql` in a Supabase project, then start each part in its own terminal:

```bash
cd server && npm install && npm run dev
cd client && npm install && npm run dev
cd admin  && npm install && npm run dev      # http://localhost:5174
```

| Where | Variables |
| --- | --- |
| `server/.env` | `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_SECRET_KEY`, `SCANNER_SECRET_KEY`, `CLIENT_URL`, `ADMIN_URL`, `LEMONSQUEEZY_API_KEY`, `LEMONSQUEEZY_STORE_ID`, `LEMONSQUEEZY_WEBHOOK_SECRET`, `SMTP_USER`, `SMTP_PASS`, `FROM_EMAIL`, `FROM_NAME` |
| `client/.env` | `VITE_API_URL`, `VITE_WHATSAPP_NUMBER` |
| `admin/.env` | `VITE_API_URL` |

Each folder has its own `vercel.json` and deploys as a separate project.

## Notes

The reminder job uses `node-cron`, which needs a server that stays running. On a serverless host, trigger it from a scheduled job instead.

## License

MIT. See [LICENSE](LICENSE).
