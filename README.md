# Mepapple admin

Order-management page for the Mepapple storefront. One static file (`index.html`), no build step, Firebase Auth + Firestore (project `mepapple-store`).

## What it does
- Email/password sign-in. Customer sign-up is now open on the storefront, but a customer who signs in here sees nothing: the rules only let the admin UID read or change orders.
- Orders list with status filter, governorate filter, date range, search (name, phone, address, id), CSV export.
- Order detail: change status (new, confirmed, shipped, delivered, cancelled) and add a note.
- Stats tab and a Product & stock tab (writes to the `products` collection).

## Security model
Everything is enforced by Firestore rules in the storefront repo (`firestore.rules`): only the admin UID can read, update or delete orders. The page itself exposes nothing but the login form to a visitor. Rotate the password in Firebase Console > Authentication if it is ever shared.

## Customer data stored
Customers can now create accounts on the storefront (Firebase Authentication, email + password). What the store holds:
- `users/{uid}`: name, phone, governorate, address, email, updatedAt. Written on the customer's first signed-in order, readable only by that customer.
- `orders`: the order fields plus `uid` when the customer was signed in. The admin can read all orders; a customer can read only their own.
- Firebase Authentication: the customer's email address, sign-in timestamps and provider metadata.

The admin page has no customer list and no way to delete a customer. To remove one, delete the user in Firebase Console > Authentication (this does not delete their orders or `users/{uid}` document; delete those in Firestore > Data).

## Run locally
`python3 -m http.server 8000`, open http://localhost:8000.

## Deploy
Any static host. With Firebase Hosting: `firebase use mepapple-store && firebase deploy --only hosting` (set `public` to this folder). Keep `noindex` in the page; the admin must never be indexed.

## Verified / not verified
- Verified on 4 Dec 2026 against the live project: sign-in, orders list, a test order placed from the storefront appeared, status change to cancelled and note saved, persisted after reload.
- Not available: deleting an order (no delete button; use Firebase Console), email/WhatsApp alerts for new orders, multiple admin users or roles, audit log, automated tests, pagination for large order counts (the list loads all orders).
- Stats and Product & stock tabs were built but only the Orders flow was exercised end to end.
- Customer accounts on the storefront were verified end to end on 5 Dec 2026 (register, log out, log in, one-click order, history). Test accounts `qa.instinct.mepapple+...@example.com` and their orders labelled "طلب اختبار - تجاهل" are still in the live project; delete them before launch.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** operations
- **Stage map:** triage view → filter/search → status workflow → stats/stock → final sign-in/order/status whole
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

## Abdo Builds Things skills in this pipeline (owner order 2026-12-19)

Extracted by studying the Abdo Builds Things channel; canonical source: https://github.com/moaazroushdy/abdo-builds-things-skills (money figures there are the creator's claims pre-expenses, never profit promises). Invoke each skill at its pipeline stage, not as parked files:

- `skills/abdo-builds-things/build-for-one-real-person/SKILL.md` — discovery/MVP scope: one real person, scattered-data pain, silent test before scaling.
- `skills/abdo-builds-things/agent-qc-before-delivery/SKILL.md` — pre-delivery gate: contact sheet, reference comparison, invented-items file before owner sees output.

Hard gates stay: approved start/proof frame before render, agent QC before delivery, break-even math before production spend, no invented numbers.
