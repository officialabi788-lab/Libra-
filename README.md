# Libra — Learn • Read • Grow

New repository starter for a bilingual Ethiopia-focused marketplace, creator storefront and learning PWA.

## Included
- Next.js 15, React 19, Tailwind CSS 4, Lucide icons and responsive mobile layout.
- Supabase email/password and magic-link authentication.
- Profile creation trigger, marketplace listings, manual payment proof upload, orders and RLS.
- Admin moderation, payment decision controls and creator verification.
- QR creator card, profile/payment account editor, bilingual UI toggle.
- Private `payment-proofs` and `digital-products` storage buckets.

## Run locally
1. Copy `.env.example` to `.env.local`.
2. Set the new Supabase project URL and anon/publishable key.
3. Run `supabase/schema.sql` in Supabase SQL Editor.
4. Sign up in Libra, then follow `supabase/OWNER_SETUP.md` to grant your owner account admin rights.
5. Run `npm install`, then `npm run dev`.

## Security and production notes
- Never place a service-role/secret key in frontend code or any `NEXT_PUBLIC_*` variable.
- Admin status is assigned through owner-controlled SQL, not a browser setting.
- RLS protects database rows and storage. Seller/admin receipt verification is a manual decision; bank transfer is not automatically verified.
- This is a runnable MVP foundation, not a regulated payment processor. Before public launch, add server-side auth-user deletion, paid-content signed download delivery, robust creator directory querying, order state transition auditing, rate limits, moderation tooling, and legal/privacy pages.
- Profile self-edit intentionally excludes `is_admin` and `is_verified`.
