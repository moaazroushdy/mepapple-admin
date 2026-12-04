# Mepapple admin

Order-management page for the Mepapple storefront. One static file (`index.html`), no build step, Firebase Auth + Firestore (project `mepapple-store`).

## What it does
- Email/password sign-in (only the admin user exists; public sign-up is disabled in Firebase Auth).
- Orders list with status filter, governorate filter, date range, search (name, phone, address, id), CSV export.
- Order detail: change status (new, confirmed, shipped, delivered, cancelled) and add a note.
- Stats tab and a Product & stock tab (writes to the `products` collection).

## Security model
Everything is enforced by Firestore rules in the storefront repo (`firestore.rules`): only the admin UID can read, update or delete orders. The page itself exposes nothing but the login form to a visitor. Rotate the password in Firebase Console > Authentication if it is ever shared.

## Run locally
`python3 -m http.server 8000`, open http://localhost:8000.

## Deploy
Any static host. With Firebase Hosting: `firebase use mepapple-store && firebase deploy --only hosting` (set `public` to this folder). Keep `noindex` in the page; the admin must never be indexed.

## Verified / not verified
- Verified on 4 Dec 2026 against the live project: sign-in, orders list, a test order placed from the storefront appeared, status change to cancelled and note saved, persisted after reload.
- Not available: deleting an order (no delete button; use Firebase Console), email/WhatsApp alerts for new orders, multiple admin users or roles, audit log, automated tests, pagination for large order counts (the list loads all orders).
- Stats and Product & stock tabs were built but only the Orders flow was exercised end to end.
