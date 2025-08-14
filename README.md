# SkillWave – $3 Digital Skills Learning Platform

Next.js + Tailwind app with:
- Course catalog
- Stripe Checkout ($3 USD per course)
- AI Tutor (OpenAI) with a demo fallback
- Login/Signup (local storage demo)

## Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Environment Variables

Create `.env.local` in the project root:

```
STRIPE_SECRET_KEY=sk_test_...
OPENAI_API_KEY=sk-...
```

If keys are missing, payments won't start and the chatbot uses a friendly demo response.

## Deploy

1. Push to GitHub.
2. Import the repo on Vercel.
3. Set env vars on Vercel (Project Settings → Environment Variables).
