# Qaffeine

Full ordering and operations platform for a café chain. Customers order from a QR code at the table, pay online, and track their order. Staff run the kitchen queue, and owners manage menus, branches, and costs from one dashboard.

## Features

- **QR table ordering.** Each table and branch has its own QR. Menu items support modifiers (size, milk, add-ons).
- **Payments.** Razorpay with a server-first flow: orders are created and verified on the server, and a webhook confirms payment even if the customer closes the tab.
- **Auth.** Phone OTP (Twilio) and Google sign-in through Supabase Auth, with separate customer, staff, and admin roles.
- **Staff dashboard.** Real-time order queue per branch using Supabase Realtime.
- **Admin dashboard.** Menu management, website content, and inventory with recipe costing so owners see real margins per item.
- **Reservations and reviews.** Table bookings, post-order reviews, and Google reviews pulled onto the site.
- **Multi-tenant by design.** Every table is scoped by branch and protected with Postgres row-level security.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite, React Router, Tailwind CSS, Framer Motion, Recharts |
| API | Vercel serverless functions (Node) |
| Data | Supabase Postgres, Auth, RLS policies |
| Integrations | Razorpay, Twilio, Google Places |

## Project layout

```
src/pages     customer, staff, and admin screens
api/          serverless endpoints: orders, otp, razorpay, reviews, staff
supabase/     SQL migrations: schema, RLS, inventory costing, payments
```

## Qaffeine Auth Setup

## Run Full App With One Command

```bash
npm run app
```

Behavior:

1. It starts Vite dev server.
2. It also starts local API server (`scripts/twilio-otp-server.mjs`) when Twilio or Google proxy credentials are present.
3. Local API server handles:
	- `POST /api/otp/send`
	- `POST /api/otp/verify`
	- `GET /api/google/reviews?placeId=...`

### Google Sign-In (Supabase)

1. In Supabase Dashboard, open Authentication > Providers > Google and enable it.
2. Add this redirect URL in Supabase and Google Console OAuth client:
	- `http://localhost:5173/login`
3. Keep your app origin in allowed JavaScript origins:
	- `http://localhost:5173`

### Customer OTP Modes

Use `VITE_OTP_PROVIDER` in `.env`:

- `supabase`: Uses Supabase phone OTP directly.
- `twilio`: Uses Twilio Verify API through local OTP server and then creates customer session via Supabase anonymous auth.

When using Twilio mode, start OTP server:

```bash
npm run otp:twilio
```

Required env values:

- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_VERIFY_SERVICE_SID`

### Bootstrap Admin and Staff Login Users

Set `SUPABASE_SERVICE_ROLE_KEY` in `.env`, then run:

```bash
npm run bootstrap:users
```

This creates/updates demo users and profile roles for admin and staff so login pages work immediately.

## Production Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for a secure production setup (Vercel + Render), required environment variables, and leak-prevention checklist.
