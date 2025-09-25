# Service Provider Payment Dashboard

A mobile-first React app to manage recurring payments to service providers (e.g., Piano, French, Gym), initiate payments via HSBC using Yapily (UK Open Banking, PISP), and send post-payment notifications via WhatsApp or Email.

## Architecture
- Frontend: React (mobile-first, responsive). Hosted on Firebase Hosting.
- Auth: Google OAuth (client-side). Session persists until logout.
- Data: Firebase Firestore (multi-user). Collections: `service_providers`, `payments`.
- Serverless: Firebase Functions for Yapily integration, webhooks, and secure writes to `payments`.
- PISP: Yapily (HSBC payment initiation).
- Messaging: WhatsApp deep link or `mailto:` with pre-filled content from a `message_template`.

## Data Model (simplified)
- `service_providers`
  - `id` (uuid), `user_id` (string)
  - `name` (string)
  - `amount_minor` (integer pence; 0 → enter at runtime)
  - `account_name`, `sort_code`, `account_no`, `reference` (strings)
  - `whatsapp_no` (digits-only E.164, no +), `email` (string)
  - `message_template` (string; tokens: `-AMOUNT-`, `-TODAY-`, `-NAME-`, `-REFERENCE-`, `-NOW-`)

- `payments`
  - `id` (uuid), `user_id` (string), `svc_provider_id` (uuid)
  - `amount_minor` (integer pence)
  - `status` (initiated | success | failed)
  - `timestamp` (timestamptz, UTC), `completed_at` (timestamptz, UTC, nullable)
  - `provider_snapshot` (object), `yapily_ids` (object)
  - `idempotency_key` (string)

See `docs/test-plan.md` for full test coverage and rules (rounding, correlation, TTL, idempotency, encoding).

## Getting Started

### 1) Prerequisites
- Node.js LTS
- Firebase CLI: `npm i -g firebase-tools`
- A Firebase project (Hosting + Functions enabled)
- Yapily app credentials (Application UUID + Secret)

### 2) Clone and install
```bash
git clone https://github.com/ferdegje/service-provider-payment-dashboard.git
cd service-provider-payment-dashboard
npm install  # when package.json is added; for now, Functions/React app will add this
```

### 3) Firebase setup
```bash
firebase login
firebase use <YOUR_FIREBASE_PROJECT_ID>
firebase init hosting functions  # select your project, JS/TS for Functions
```

### 4) Configure secrets (MVP via Functions config)
```bash
firebase functions:config:set \
  yapily.application_uuid="<YOUR_APP_UUID>" \
  yapily.secret="<YOUR_SECRET>"

# Optional app settings
firebase functions:config:set \
  app.return_url="https://<your-firebase-domain>/return" \
  app.ttl_hours="2"
```

Alternative: Google Secret Manager can be used for production-hardening.

### 5) Local secret file (temporary)
- `yapily.json` is ignored by git. Keep it locally only until secrets are stored in Firebase.
- Do NOT commit secrets.

## Functions (planned endpoints)
- `createPayment` (HTTPS, Auth):
  - Input: `svcProviderId`, `amount_minor`, `returnUrl`
  - Validates ownership and idempotency, creates `payments`, calls Yapily, returns redirect URL + `state`.
- `webhook` (HTTPS, public):
  - Validates signature (if available); updates payment status idempotently; sets `completed_at`.
- `manualConfirm` (Callable, Auth):
  - Validates `state` + TTL; transitions to `success`; sets `completed_at`.

Clients never write to `payments` directly; all writes occur via Functions.

## Firestore Security (summary)
- `service_providers`: user-scoped read/write (user_id == request.auth.uid)
- `payments`: user-scoped read; write denied for clients (only Functions write)

## Messaging Rules
- WhatsApp: `https://wa.me/<digits-only-E164>?text=<urlencoded>`; truncate text gracefully if ≥ 2000 chars
- Email: `mailto:<email>?subject=<encoded>&body=<encoded>`; line breaks as `%0A`

## Timezone & Currency
- GBP-only; amounts stored in integer pence
- Store timestamps in UTC; display in Europe/London with DST

## Test Plan
See `docs/test-plan.md` for detailed acceptance criteria, edge cases, and negative tests.

## Roadmap
- MVP: Auth, Admin CRUD, Dashboard, Initiate payment, Manual confirm, Messaging
- Post-MVP: History page, automated webhook reconciliation, error UX, role-based access

## License
MIT (add a LICENSE file if desired)
