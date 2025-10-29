# Holiday Karaoke (starter)

A starter Next.js + TypeScript app for a holiday-themed karaoke website with subscription options (Stripe Checkout).

Features
- Next.js + TypeScript scaffold
- Stripe Checkout integration for subscriptions
- Simple karaoke player component that displays synced lyrics
- Placeholder song metadata and sample pages
- Ready to deploy to Vercel (or your hosting of choice)

Quick start
1. Copy or clone this repo.
2. Install dependencies:
   npm install
3. Create a .env.local file with:
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_SUCCESS_URL=http://localhost:3000
   STRIPE_CANCEL_URL=http://localhost:3000/pricing
4. Run locally:
   npm run dev
5. Create Stripe Products/Prices (Subscriptions) in the Stripe Dashboard and set the price IDs as environment values (or edit /pages/pricing.tsx).

Security & legal
- Do not commit secret keys.
- Karaoke tracks are often copyrighted. Obtain proper licensing before publishing or selling access to tracks.

License
MIT
