# Temag Electronics website

Responsive electronics business website with About, Services, product catalogue, customer registration/login, enquiries, WhatsApp links, photo gallery, Paystack checkout integration and a private administrator dashboard.

## Run locally (Windows / Mac)
1. Install Node.js 20 or newer from https://nodejs.org/.
2. Extract this ZIP and open a terminal in the `temag-electronics` folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env` (on Windows: `copy .env.example .env`; on Mac/Linux: `cp .env.example .env`).
5. Edit `.env`: set a long random `SESSION_SECRET` and a private `ADMIN_PASSWORD`. Keep `.env` secret; do not upload it to GitHub.
6. Run `npm start` and open http://localhost:3000.
7. Admin dashboard: http://localhost:3000/admin.html.

## WhatsApp contacts
Both numbers are included as WhatsApp links:
- 09032935099: https://wa.me/2349032935099
- 07047299240: https://wa.me/2347047299240

## Administrator dashboard
Sign in at `/admin.html` using the `ADMIN_EMAIL` and `ADMIN_PASSWORD` values in `.env`. You can add/update/remove products, view customer registrations and enquiries, view orders/payment status, and upload/delete gallery photos. To update an existing product, enter the same Product ID. The dashboard is protected by a server-side session.

## Business details to review
The site currently shows Omisore Street, Ile-Ife, Osun State and temagelectronics@gmail.com. Confirm these are still correct. Starter product prices are illustrative estimates; update them in the admin dashboard before advertising or accepting orders. Upload genuine photos of your own work.

## Online payments
Paystack checkout is integrated but will not accept payments until you create/verify your Paystack merchant account and set `PAYSTACK_SECRET_KEY` on the server. Start with a TEST key. The secret key must never be placed in browser JavaScript, public files or sent to customers. Test payment verification before switching to a live key. Add webhook handling and reconcile orders before fulfilling high-value orders.

## Deploy / publish
This is an Express Node.js app. Deploy it to a Node-compatible host (for example Render): create a Web Service from your GitHub repository, use `npm install` as the build command and `npm start` as the start command. Add environment variables from `.env.example` in the host's private environment settings. Use a persistent disk and set `DATABASE_FILE` to a file on that disk (for example `/var/data/temag.sqlite`) so accounts, enquiries and products persist. Set `NODE_ENV=production`, a strong `SESSION_SECRET`, and `SITE_URL` to the final HTTPS website address. Uploads also need persistent storage or an object-storage service if your host has an ephemeral filesystem.

To use `www.temagelectronics.com`, register the domain with a domain registrar, add it under the hosting provider's custom-domain settings, and copy the exact DNS records the host gives you. The domain is not purchased or connected by this code package.

## Before launch
Add a privacy policy, terms, refund/returns policy, accurate prices, business details, and hosting backups. Use HTTPS. Do not share admin credentials. A hosting plan with persistent storage is important for this SQLite-based starter deployment.
