# Toy Store — full-stack ecommerce starter

A responsive US-focused toy shop built with Next.js App Router, TypeScript, Supabase/Postgres and Stripe Checkout. Includes product catalog, product detail pages, local-storage cart, US checkout, card/COD order flow, Stripe webhook, SEO metadata/sitemap, marketing copy, and customer-facing policy pages.

## 1. Requirements
- Node.js 20.9+ and npm
- A Supabase project
- A Stripe account (start in test mode)

## 2. Install
```bash
npm install
cp .env.example .env.local
```
Fill `.env.local` with the Supabase project URL, anon key, service-role key, Stripe test secret/publishable keys, webhook secret, and public site URL.

## 3. Database
In Supabase → SQL Editor, run `supabase/schema.sql`. It creates products, profiles, orders and order_items and inserts sample products. Product images can be replaced with your own uploaded images or public image URLs.

## 4. Run locally
```bash
npm run dev
```
Open http://localhost:3000. The shop displays demo products when Supabase is not configured, but checkout requires a working database and Stripe configuration.

## 5. Stripe webhook
For local testing, install Stripe CLI and forward events:
```bash
stripe listen --forward-to localhost:3000/api/stripe-webhook
```
Copy the `whsec_...` value into `STRIPE_WEBHOOK_SECRET`. In Stripe Dashboard for production, create a webhook endpoint at `https://YOUR_DOMAIN/api/stripe-webhook` and subscribe to `checkout.session.completed`.

## 6. Deploy
Deploy the repository to Vercel. Add every `.env.example` variable in Project → Settings → Environment Variables. Set `NEXT_PUBLIC_SITE_URL` to the production HTTPS domain. Configure the Stripe production webhook and switch to live Stripe keys only after testing.

## Important launch work still required
This is a functional starter, not a turnkey legally/commercially verified store. Before accepting real orders:
- Create an admin user in Supabase Auth and set their `profiles.role` to `admin` manually in SQL Editor.
- Create an admin user in Supabase Auth, then add a `profiles` row for that user with `role = 'admin'`. The `/admin` dashboard supports product creation/hiding and order status updates. Product image upload currently uses a hosted image URL; configure Supabase Storage for direct uploads if desired.
- Add customer login/order history, password reset, inventory reservation/locking, idempotent webhook handling, email receipts, shipping/tax integrations, rate limiting, bot protection, monitoring and backups.
- Review state sales-tax nexus, toy product safety/age labeling, privacy, returns, accessibility and consumer-protection requirements with qualified professionals.
- Confirm COD service area, carrier, shipping rates, delivery estimates and return workflow.
- Replace placeholder contact details, sample products, sample ratings, policy drafts and stock photos with accurate business information and licensed product photography.

## Security notes
- Never expose `SUPABASE_SERVICE_ROLE_KEY` in browser code or a `NEXT_PUBLIC_` variable.
- Stripe Checkout keeps raw card data off this application.
- The checkout API fetches current product prices and stock from Supabase; it does not trust prices sent by the browser.
- Add authentication and authorization to any future admin API before production use.

## Project map
- `app/` routes, metadata, checkout and webhook
- `components/` shared UI and add-to-cart control
- `lib/` Supabase, Stripe, product and type helpers
- `supabase/schema.sql` schema and starter catalog
