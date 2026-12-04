# AIU-WORLD

Campus portal for **Albukhary International University (AIU)** — Next.js 16, React 19, Tailwind CSS 4, Supabase.

## Features
- Home — hero, stats, highlights
- Countries — international student breakdown
- Events — campus events listing
- Sports — sports programs
- Admin — Supabase-backed dashboard

## Tech Stack
- Next.js 16 (App Router)
- React 19 + Tailwind CSS 4
- TypeScript 5
- Supabase (@supabase/supabase-js)
- ESLint 9

## Getting Started
1. `npm install`
2. Create `.env.local` with NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
3. `npm run dev` then open http://localhost:3000

## Scripts
- `npm run dev` — dev server
- `npm run build` — production build
- `npm run start` — production server
- `npm run lint` — ESLint

## Structure
```
src/app/          pages (home, countries, events, sports, admin)
src/components/   Navbar, Hero, Stats, Countries, Events, Sports, Footer
src/lib/          supabase.ts
public/           logos, campus images
```

## License
© Albukhary International University. All rights reserved.
