# HANDOFF.md — Current State & Active Priorities

**Last Updated:** 2026-12-13

## What Is Live Right Now
- **Official Showcase (`orbstudios.vercel.app`):** Neo-brutalist arcade landing page (`src/pages/Landing.tsx`), 16-card Starter Deck 01 grid + modal, 32-review Wall of Love carousel, Mystery Pack gacha, and Web Audio sound effects (`src/utils/sound.ts`).
- **Play Page (`src/pages/Play.tsx`):** Currently a CRT "Under Construction" cabinet placeholder linking out to `https://orbtcg.vercel.app`.
- **Supabase Keep-Alive:** `.github/workflows/supabase-keepalive.yml` runs twice daily (`0 4,16 * * *`) against Mumbai project `qmmchgkamlqzwxxwqnyz`.
- **Discord Bot (`../discord-bot/worker.js`):** Deployed on Cloudflare Workers (`OrbStudiosBot v2.2`).

## Immediate Open Tasks
1. **Landing Page Copy Alignment:** Update `HowTo` in `src/components/sections2.tsx` (currently says "12 creatures + 3 trick cards") and review `src/data/cards.ts` showcase move descriptions to align with canonical Orb TCG rules.
2. **Build `/gallery`, `/shop`, and `/arena`:** Migrate core game functionality from `orbtcg.vercel.app` into `orb-studios/orb` (Vite + React 19 SPA + Supabase).
3. **Art & Assets:** Add Lakshya's newer cards to the repo, export lossless PNGs of the cards + transparent logo/card-back PNGs, and track Lakshya's ongoing card art polish.
4. **Discord Server Setup:** Both the Public and Private Discord servers exist, but neither is properly set up yet (needs channel/category structure, Community/AutoMod config, and bot integration).
