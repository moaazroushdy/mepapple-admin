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
