# AGENTS.md — Orb Studios Autonomous Agent Guidelines

## Project Overview
- **Studio:** **Orb Studios** — two-person indie game studio in India (Anirudh Gupta & Lakshya Singh, 50/50 equal partnership).
- **Flagship Game:** **orb** / **Orb TCG** — retro-arcade trading card game for both physical paper play and browser duels.
- **Repository:** `git@github.com:orb-studios/orb.git` (`https://orbstudios.vercel.app`)
- **Legacy Reference Game:** `https://orbtcg.vercel.app`
- **Tech Stack:** **Vite 7 + React 19 + TypeScript + Tailwind CSS v4** SPA, deployed on Vercel, backed by Supabase.
- *(Private founder context, internal IDs, `HANDOFF.md`, and `discord-bot/` live in the private `orb-studios/orb-hq` repository.)*

---

## Mandatory Rules

### 1. Zero-AI Card Art & Excluded Cards
- **NEVER** generate, alter, or replace creature card illustrations or the `orb` logo/card-back with generative AI. All creature art is 100% hand-drawn by Lakshya.
- **Permanently Excluded Cards:** `Centaur` and `Quetzalcoatlus` were AI-generated/modified and are permanently excluded—never re-add them.

### 2. Git Branch, PR, Sync & Approval Workflow
- **Before every task:** Run `git pull` and read `AGENTS.md` (plus `orb-hq/PROJECT_CONTEXT.md` and `orb-hq/HANDOFF.md` if available).
- **Branching:** Never push directly to `main` during autonomous agent runs. Work on a dedicated branch (`feature/<handle>-...`, `fix/<handle>-...`, `art/<handle>-...`).
- **Verification:** Run `npm run build` and ensure it exits 0 before committing.
- **Pull Requests:** Push the branch and run `gh pr create` with the Multica issue ID (`ORB-X`) in the PR title so Multica auto-links it.
- **Both-Founder Confirmation:** Never merge major architectural changes, alter canonical card stats/rules/IP, change Supabase/Cloudflare/Vercel production settings, or run destructive commands without explicit confirmation from **both** Anirudh and Lakshya.
- **Never commit secrets** (`.env`, API keys, tokens).
