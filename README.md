# VEXORA GLOBAL — multi-vendor marketplace

A Node.js/Express marketplace starter for a real deployment. It includes a responsive storefront, customer accounts, seller applications, seller product management, an administrator control room, order records, commission accounting, and Paystack NGN checkout with server-side verification and signed webhooks.

> **Launch status:** this is deployable application code, not an already-hosted business. It cannot accept live payments until you configure and test your own Paystack merchant account, secrets, hosting, domain, delivery operations, and legal/business policies. It is an MVP and still needs a professional security and operational review before handling substantial public traffic.

## Included

- Responsive black, cream and gold storefront with search and eight categories.
- Customer registration, sign-in, sign-out and order history.
- Shopping bag and delivery form.
- Seller applications; administrators approve, reject or suspend sellers.
- Approved sellers can list and remove products and view paid orders and seller earnings.
- Admin dashboard for sellers, products, orders and manual seller payout records.
- Paystack transaction initialization, server-side verification and HMAC-SHA512 webhook signature validation.
- SQLite data storage and SQLite-backed sessions (sessions survive process restarts when the data directory is persistent).
- Password hashing, secure production cookie settings, login/register rate limiting, Helmet headers and same-host Origin checks for browser POST requests.

## Important current limitations

- Checkout currency is NGN only. International card support depends on Paystack approval; FX conversion and multi-currency checkout are not included.
- Seller payouts are a ledger only. An administrator must transfer seller funds using a separately approved banking/payment process and then mark the ledger item paid. No automatic split settlement is implemented.
- Delivery addresses are collected, but courier booking, shipping rates, tracking, duties, returns automation and country availability are not integrated.
- Sellers provide an image URL; image upload/storage moderation is not implemented.
- Email is optional and requires SMTP credentials. WhatsApp notifications are not connected.
- Demo products are seeded for preview. Replace them with real products and images you have permission to use before launch.
- The application needs a security review, tested backup/restore process, privacy policy, terms, seller agreement, refund/returns policy, prohibited-items rules and customer support contact before public launch.

## Deploy on Render

1. Upload this project folder to a **private** GitHub repository.
2. In Render, create a new **Web Service** and connect that repository.
3. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. Add a persistent disk mounted at `/var/data` (at least 1 GB to start).
5. Add the environment variables listed below. Set `NODE_ENV=production`, `PORT=10000`, `DATA_DIR=/var/data`, and `BASE_URL` to the HTTPS Render URL or your custom domain.
6. Deploy. Visit `/api/health`; it should return `{ "ok": true, "app": "VEXORA GLOBAL" }`.
7. Configure your custom domain and HTTPS in Render when ready.

Do not commit `.env`, database files, payment keys, passwords or bootstrap tokens. The `.env.example` file is a template only.

## Required environment variables

- `NODE_ENV=production`
- `PORT=10000`
- `BASE_URL=https://your-live-domain`
- `DATA_DIR=/var/data`
- `DB_FILE=data.sqlite`
- `SESSION_SECRET`: random secret, at least 32 characters
- `ADMIN_EMAIL`: the email address you will use for the first administrator account
- `ADMIN_BOOTSTRAP_TOKEN`: a separate long random secret used once to enable administrator access
- `PAYSTACK_SECRET_KEY`: begin with your Paystack test secret key (`sk_test_...`)
- `PLATFORM_COMMISSION_PERCENT`: marketplace commission percentage (default 10)

Optional email variables: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM`.

Generate two different random secrets; for example, use a password manager's password generator. Never send either secret in a public chat or put them in frontend JavaScript.

## Create the administrator account

1. Set `ADMIN_EMAIL` to an email address you control and set `ADMIN_BOOTSTRAP_TOKEN` to a long random secret in Render environment variables.
2. Register on the deployed website using that exact email address and a strong password (10+ characters).
3. While signed in with that account, open the browser developer console or send an authenticated POST request to `/api/admin/bootstrap` with JSON body `{ "token": "YOUR_ADMIN_BOOTSTRAP_TOKEN" }`.
4. Sign out and sign in again. The account should now have administrator access.
5. Keep the bootstrap token private. The endpoint only works while no administrator exists.

If you cannot use a browser developer console on your phone, complete this one-time request from a trusted computer or ask a developer to do it securely. Do not share your password or token with anyone.

## Paystack test and live setup

1. Create and verify your Paystack merchant account.
2. Add the test secret key to Render as `PAYSTACK_SECRET_KEY`.
3. Set the webhook URL in Paystack to `https://YOUR_DOMAIN/api/paystack-webhook`.
4. Test successful, failed, abandoned and duplicate payments, including stock/order behaviour, before launch.
5. Only switch to a live secret key after Paystack approves your business and the website, and after end-to-end tests pass.

The secret key must stay on the server. Never place it in `public/app.js` or HTML.

## Run locally

Requires Node.js 20 or newer.

```bash
cp .env.example .env
# Edit .env with local values; use a test Paystack key only
npm install
npm start
```

Open `http://localhost:10000` if `PORT=10000`, otherwise use the configured port.

## Before inviting the public

- [ ] Deploy to a persistent host and verify health endpoint.
- [ ] Configure administrator account and protect credentials.
- [ ] Configure Paystack test mode and complete payment testing.
- [ ] Verify database and session persistence after a redeploy/restart.
- [ ] Configure SMTP and test customer receipts.
- [ ] Replace demo inventory and sample images.
- [ ] Set real shipping zones, prices, delivery times and returns process.
- [ ] Publish accurate privacy, terms, seller agreement and refund policies.
- [ ] Establish seller identity checks, prohibited product rules, dispute handling and payout procedures.
- [ ] Complete security review, backup/restore test and load testing.
- [ ] Obtain payment provider approval before switching to live payments.
