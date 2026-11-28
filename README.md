# Golf Charity Platform: Frontend

Next.js frontend for a golf subscription platform: members log their Stableford scores, enter monthly prize draws, and support a charity with every payment.

**Backend API:** [Charity_BACKEND](https://github.com/Sakshamebdev873/Charity_BACKEND)

## What's inside

### Member dashboard (`/dashboard`)
- **Onboarding** and **subscription** (monthly or yearly), with a `SubscriptionGuard` protecting paid pages
- **Scores**: keep your latest 5 golf scores, which act as your draw numbers
- **Draws**: upcoming and past draws with your match results
- **Winnings**: prizes won and payout status
- **Charities**: browse charities, choose yours, and see your **donations**
- **Notifications** and **settings**

### Admin panel (`/admin`)
- Manage **users**, **charities** and **charity events**
- Create, simulate and publish **draws**
- Verify **winners** and track payouts
- **Reports** and platform **config**

### Auth
- Register, login, email verification and check-email flows

## Tech stack

Next.js 14 (App Router) · TypeScript · Redux Toolkit · Tailwind CSS · Framer Motion · next-cloudinary · react-hot-toast

## Getting started

```bash
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:5000/api" > .env.local   # point to the backend
npm run dev
```

Open http://localhost:3000.
