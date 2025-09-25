# Service Provider Payment Dashboard — Test Plan

Version: 1.0
Date: 2025-09-25
Owner: Cascade

## Scope
This document enumerates the functional and non-functional test cases for the Service Provider Payment Dashboard. It is designed to guide development and validation of a frontend-first, mobile-focused React application hosted on Firebase Hosting (no S3/CloudFront) with Google Sign-In (OAuth), Firebase for data (Firestore) and audit logging, and Yapily as the PISP for HSBC payment initiation via Firebase Functions. Messaging is via WhatsApp or default email client redirection with prefilled text.

## Assumptions & Architecture Notes
- Authentication: Google OAuth on the client. Session persists until explicit logout.
- Data store: Firebase (Firestore) with two primary collections: `service_providers` and `payments` (matching provided schema) plus multi-user fields. Timestamps stored in UTC; UI renders Europe/London (BST) with DST awareness.
  - Money representation: store amounts in minor units as integers (pence) to avoid float issues; render as GBP with formatting in UI.
  - Currency: GBP only.
  - Referential integrity: Firestore has no foreign keys. Integrity is enforced by the app/server:
    - On payment initiation, Functions verify the `svc_provider_id` belongs to the authenticated `user_id`.
    - A `provider_snapshot` is stored on the payment to preserve audit details even if the provider changes or is deleted.
- Hosting: Firebase Hosting + Firebase Functions. Secrets (e.g., PISP API keys, webhook signing secrets) are not exposed to the client; the serverless layer handles:
  - Payment initiation server-to-server with Yapily
  - Yapily webhooks handling (payment status updates) or polling if needed
  - Optional: Security rules enforcement for admin actions
- Payment Flow: From dashboard, user initiates payment. We create a `payments` record (status = `initiated`), redirect to HSBC via PISP authorize URL. On return, the app shows a confirmation UI. If webhooks confirm success automatically, the UI reflects it; otherwise, the user can confirm manually (happy path first).
- Messaging: On success, app redirects user to WhatsApp (wa.me) with prefilled message if `whatsapp_no` exists; otherwise opens `mailto:` link.
- Mobile-first UI, responsive enough for tablet/desktop.
- Focus: Happy path first, with basic negative tests listed for backlog.

## Data Model
- service_providers
  - id (uuid, pk)
  - user_id (string) — owner user id (from Google auth); records are private to this user for MVP
  - name (text)
  - amount_minor (integer) — pence; 0 means “Enter amount at runtime”
  - account_name (text)
  - sort_code (text)
  - account_no (text)
  - reference (text)
  - whatsapp_no (text, nullable, E.164 without + e.g., 4479...)
  - email (text, nullable)
  - message_template (text) — supports tokens: `-AMOUNT-`, `-TODAY-`, `-NAME-`, `-REFERENCE-`, `-NOW-`

- payments
  - id (uuid, pk)
  - user_id (string) — payer user id; must match the authenticated user
  - svc_provider_id (uuid, fk → service_providers.id)
  - amount_minor (integer) — pence actually paid
  - timestamp (timestamptz)
  - status (text) → `initiated` | `success` | `failed`
  - provider_snapshot (object, optional) — copy of bank details/reference at initiation time for audit integrity
  - yapily_ids (object, optional) — consent/payment ids for correlation
  - idempotency_key (string) — computed per initiation to dedupe retries (e.g., user+provider+ts)
  - completed_at (timestamptz, nullable) — set when entering terminal status (`success`/`failed`)

## Test Categories
1. Authentication & Access Control
2. Service Provider Management (Admin)
3. Dashboard Rendering & UX
4. Payment Initiation Flow
5. Payment Return & Confirmation
6. Post-Payment Messaging
7. Payment History & Last Paid Calculations (post-MVP)
8. Timezone & Date Handling
9. Mobile Responsiveness & UX
10. Audit Trail & Logging
11. Security & Permissions
12. Negative & Edge Cases (backlog)

---

## 1) Authentication & Access Control

- A1: Redirect unauthenticated users to Login
  - Given: User is not authenticated
  - When: App loads root URL
  - Then: Login screen is shown; dashboard and admin routes are inaccessible; direct route navigation redirects to login

- A2: Google OAuth login success
  - Given: User initiates Google sign-in
  - When: OAuth completes successfully
  - Then: App stores session; user is redirected to dashboard

- A3: Session persists until logout
  - Given: User previously logged in
  - When: User reloads app or returns later
  - Then: User remains logged in; no login prompt shown

- A4: Logout clears session
  - Given: User is logged in
  - When: User taps Logout
  - Then: Session is cleared; return to Login; protected routes blocked

- A5: Protected routes require auth
  - Given: User not logged in
  - When: Navigates to `/dashboard`, `/payments`, `/admin`, `/spend`
  - Then: Redirect to login

## 2) Service Provider Management (Admin)

- S1: Admin page access control
  - Only authenticated users can access Admin (for MVP, all authenticated users are admins unless role-based is added later)
  - Admin operations are scoped to the authenticated user; only their own `service_providers` are visible/editable

- S2: Create provider with default amount > 0
  - Given: Admin fills provider form with amount = 30.00
  - Then: Provider created; appears on dashboard with amount displayed

- S3: Create provider with default amount = 0
  - Given: Admin fills provider form with amount = 0
  - Then: Provider created; dashboard shows “Enter amount” label

- S4: Edit provider details
  - Change name, bank fields, reference, message, whatsapp_no/email
  - Verify updates reflect on dashboard and in subsequent payment initiation

- S5: Delete provider
  - Given: Admin deletes provider
  - Then: Provider removed from dashboard; payments history remains intact (do not cascade delete); existing payments display using `provider_snapshot`

- S6: Validation rules
  - Name required
  - If whatsapp_no present, must be digits-only E.164 without leading + (e.g., 447...)
  - If email present, valid email format
  - Bank fields non-empty strings; sort_code format `NN-NN-NN` or `NNNNNN` accepted; account_no numeric length 6–10
  - user_id is automatically set from authenticated user; cannot be changed client-side

## 3) Dashboard Rendering & UX

- D1: Providers list populates dynamically
  - Given: Providers exist in Firestore for the authenticated user
  - Then: One button per provider renders (only the user’s providers)

- D2: Provider card content
  - Shows name; shows formatted amount (£xx.xx) or “Enter amount”; shows last paid date and relative days since

- D3: Last paid fallback
  - If no payments yet, show “Never paid” (or similar)

- D4: Loading and empty states
  - While fetching providers/payments, show skeleton/loading
  - If no providers, show guided empty state with link to Admin

- D5: Pull-to-refresh (mobile) or refresh control

## 4) Payment Initiation Flow

- P1: Initiate with default amount > 0
  - Click provider with amount 30.00
  - App creates `payments` record: status `initiated`, timestamp now, amount_minor 3000, user_id set
  - App calls Firebase Function to create Yapily payment & obtain redirect URL
  - App redirects to HSBC authorization

- P2: Initiate with runtime amount (default = 0)
  - Click provider with amount = 0
  - App prompts for amount
  - On confirmation, record `initiated` payment with provided amount_minor (pence) and redirect as above

- P3: Reference, account, sort code, account name used in initiation payload
  - Verify Yapily payload contains provider banking details and reference

- P4: Prevent double initiation
  - Rapid double-tap on a provider should create at most one `initiated` record and one redirect

- P5: Amount precision
  - Amounts displayed with 2 decimals in GBP; storage uses integer pence to avoid float issues

- P6: Rounding and normalization to pence
  - Given user inputs 30, 30.0, 30,00, or 30.005
- R0: Return correlation required
  - After bank/HSBC flow, user returns to app `return_url` with `state` (nonce) and Yapily identifiers (e.g., `paymentId`/`consentId`)
  - The app/Function maps `state` and Yapily IDs to the exact `payments` record; do NOT use "latest initiated for provider"

- R1: Return URL handling (manual confirm)
  - If no webhook update yet, show a confirm payment success button bound to the correlated `payments` record

- R2: Manual success confirmation updates record
  - User taps confirm; the client calls a callable Function which validates correlation and TTL, then updates status to `success` and sets `completed_at` (UTC now)

- R3: Automatic status via webhook (when implemented)
  - Given: Yapily webhook hits Firebase Function endpoint
  - When: Status = succeeded
  - Then: Firestore payment is updated to `success` and `completed_at` is set; UI reflects success state on return/poll

- R4: Idempotent updates
  - Confirm action or webhook repeated does not create duplicate records or regress state

- R5: State mismatch or tampering
  - If `state`/IDs do not match any `initiated` payment for the user, block the transition, show an error, and create an audit entry for mismatch

- R6: Stale initiation TTL
  - If an `initiated` payment is older than 2h, manual confirmation is disabled or warns; user is prompted to re-initiate; webhook may still finalize if it arrives later per provider behavior

## 6) Post-Payment Messaging

- M1: WhatsApp redirection on success
  - Given: Provider has `whatsapp_no`
  - When: Payment transitions to `success`
  - Then: App opens `https://wa.me/<number>?text=<encoded_message>` in same/new tab; message is URL-encoded; if length ≥ 2000 chars, truncate gracefully with ellipsis

- M2: Email redirection fallback
  - Given: Provider has no `whatsapp_no` but has `email`
  - When: Payment transitions to `success`
  - Then: App opens `mailto:<email>?subject=<encoded_subject>&body=<encoded_body>`; subject/body are URL-encoded; line breaks encoded as `%0A`

- M3: Message tokens expansion
  - Given: Provider `message_template` contains `-AMOUNT-`, `-TODAY-`, `-NAME-`, `-REFERENCE-`, `-NOW-`
  - When: Message generated
  - Then: `-AMOUNT-` → £xx.xx; `-TODAY-` → local date (Europe/London); `-NOW-` → local date and time; `-NAME-` → provider name; `-REFERENCE-` → provider reference

- M4: No contact configured
  - Given: Neither `whatsapp_no` nor `email` present
  - Then: App shows in-app toast, no redirect

## 7) Payment History & Last Paid Calculations

- H1: Dashboard last paid date accuracy
  - Uses most recent `success` payment for provider

- H2: Relative days calculation
  - Shows “X days ago” based on BST local time; edge cases across DST transitions covered

- H3: History page (if provided)
  - Post-MVP: Lists payments with amount, status, timestamp; sortable and filterable by provider and scoped to user

## 8) Timezone & Date Handling

- T1: Store timestamps in UTC
- T2: Render in Europe/London
- T3: Day difference calculation honors local day boundaries (e.g., late-night payments)

## 9) Mobile Responsiveness & UX

- U1: Mobile-first layout
  - Touch targets ≥44px; readable typography; sticky action buttons

- U2: iOS/Android browsers
  - Confirm behavior on Safari iOS and Chrome Android for redirects to HSBC, WhatsApp, and `mailto:`

- U3: Performance
  - First contentful paint acceptable on 3G/4G; light bundle size

## 10) Audit Trail & Logging

- L1: Create audit record on key events
  - Login, logout
  - Provider CRUD
  - Payment initiation (with correlation id/consent id)
  - Payment status changes
  - Messaging triggers

- L2: Audit records immutable and timestamped (UTC)

- L3: Link audit events to user id and payment id where applicable

## 11) Security & Permissions

- Q1: Firestore security rules
  - Only authenticated users read providers and payments scoped to their own `user_id`
  - Only admin users can create/update/delete providers (if role-based implemented); in MVP, users can only manage their own providers
  - Clients never write to `payments` collection directly (create/update/delete are server-only).
  - Manual confirm is implemented as a callable Function which performs validation and writes the transition server-side.
  - Functions must validate on payment initiation that the referenced `svc_provider_id` exists and belongs to the current `user_id`.

- Q2: Secrets isolation
  - Yapily API keys only in Firebase Functions runtime or Secret Manager
  - Webhook endpoint validates signatures (if provided) and correlates to payment docs by consent/payment id and user_id

- Q3: Input validation client-side (with basic sanitization)
  - All user-entered amounts validated as non-negative finite numbers and converted to integer pence before write
  - WhatsApp numbers sanitized to digits-only E.164 (no +)
  - Email subject/body properly encoded prior to navigation

## 12) Negative & Edge Cases (Backlog for after happy path)

- N1: Payment failed at bank
  - Return with status=failed via webhook or user reports failure; update record to `failed`; no messaging

- N2: User cancels at bank and returns
  - Payment remains `initiated`; show retry or mark as `failed`

- N3: Network failures during initiation
  - Show retry; ensure no duplicate `initiated` records

- N4: Webhook arrives before return
  - UI should already reflect success on landing

- N5: Duplicate webhook delivery
  - Idempotent update; no duplicate side effects

- N5b: Client double-tap on initiation
  - Only one payment is created due to `idempotency_key`; no duplicate side effects

- N6: Invalid whatsapp_no or email
  - Gracefully fall back, surface validation on Admin edit

- N7: Multiple currency support (future)

- N8: Large amount values; zero or negative inputs rejected at prompt

- N9: Concurrent edits to provider while paying
  - Payment uses snapshot of details at initiation time

- N10: Timezone boundary at midnight
  - Last paid displays correctly pre/post midnight transitions

- N11: Orphan reference after provider deletion
  - Payments remain readable; dashboard no longer lists the deleted provider; history displays using `provider_snapshot` fields

## Test Data
- Providers:
  - Gym: amount_minor=3000, whatsapp_no set, message_template="Paid -AMOUNT- on -TODAY- for -NAME- (ref -REFERENCE-) at -NOW-"
  - Piano: amount_minor=0, email set, message_template="Payment of -AMOUNT- sent on -TODAY- (ref -REFERENCE-)"
  - French: amount_minor=2050, no whatsapp/email (to test no-contact)

- Users:
  - Authenticated user (admin by default for MVP); data is isolated per user via `user_id`

## Acceptance Criteria (Happy Path)
- Auth-only access to dashboard/admin/spend routes
- Providers render correctly with amounts and last paid
- Payment initiation creates `initiated` record and redirects to HSBC via PISP
- On return, user can confirm success; status updates to `success`
- Success triggers WhatsApp or Email redirection with tokenized message
- History and last paid reflect successful payment
- Audit entries recorded for key events
- Mobile UX smooth on iOS Safari and Android Chrome

## Out-of-Scope (for first iteration)
- Full failure handling UX
- Automated reconciliation without webhook
- Role-based access control beyond MVP
 - Payment history page and filters (to be implemented post-MVP)

## Notes on PISP Provider (Yapily)
- The implementation uses Yapily via Firebase Functions. Key aspects:
  - UK Open Banking coverage (HSBC consumer accounts)
  - PIS redirect flow with return URL and consent/payment identifiers
  - Webhooks (if enabled) or polling to confirm status
  - Idempotency keys and correlation IDs stored on `payments` documents


