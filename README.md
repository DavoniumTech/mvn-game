# MVN GAME

**THINK. CREATE. COMPETE.**

MVN GAME is a mobile-first social challenge playground by MEMVONIX.

## First frontend foundation
- Responsive React + TypeScript + Vite app
- Three original SVG illustrations in public/assets
- Daily Mind, Creative Arena and Friend Battle mode selector
- Mobile navigation and reduced-motion support

## Run locally
```bash
npm install
npm run dev
```

## Planned product modes
1. Daily Mind Challenge — five open-answer prompts with transparent scoring.
2. Creative Arena — short submissions with community voting and moderation.
3. Friend Battle — shareable challenge links and asynchronous score comparison.

## Backend plan
Supabase will provide authentication, PostgreSQL, row-level security and trusted server-side scoring. Cloudflare R2 can be added later for larger media libraries. Never commit secrets or service-role keys.

## Current limitations
This is a frontend prototype. Authentication, global leaderboards, persistent scores, moderation and real multiplayer are not connected yet.
