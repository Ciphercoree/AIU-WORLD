# AIU-WORLD

Campus portal for **Albukhary International University (AIU)** — Next.js 16, React 19, Tailwind CSS 4, Supabase.

## Features
- Home — hero, stats, highlights
- Countries — international student breakdown, loaded from Supabase, with search
- Events — campus events listing
- Sports — sports programs
- Admin — dashboard layout (sample data for now)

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
© 2026 Musa Abdulkodir Olayiwola ([Ciphercore](https://github.com/Ciphercoree)). All rights reserved.

This is an independent student project. It is not affiliated with or endorsed by Albukhary International University. The university's name, logos and images belong to the university.
