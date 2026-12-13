# AGENTS.md — Orb Studios Autonomous Agent Guidelines

## Project Overview
- **Studio:** **Orb Studios** — two-person indie game studio in India operating on a **₹0.00 / $0.00** zero-cost indie model (50/50 equal partnership).
- **Flagship Game:** **orb** / **Orb TCG** — retro-arcade trading card game for both physical paper play and browser duels.
- **Repository:** `git@github.com:orb-studios/orb.git`
- **Official Showcase / Future Platform:** `https://orbstudios.vercel.app`
- **Legacy Working Game (Active Reference):** `https://orbtcg.vercel.app` (`lakshyare/orb`)
- **Tech Stack:** **Vite 7 + React 19 + TypeScript + Tailwind CSS v4** SPA (chosen over Next.js for zero-latency client-side gameplay), deployed on Vercel, backed by **Supabase** (`ap-south-1`, Mumbai).

---

## Team & Roles
- **Anirudh Gupta** (`anonspud` / `AnAnonymousPotato`) — **Co-Founder & Tech Lead**: Web engineering, architecture, cloud/DB/bot infrastructure, GitHub & Vercel ops, PR reviews, and AI-assisted coding.
- **Lakshya Singh** (`ganu` / `lakshyare`) — **Co-Founder, Original Creator & Lead Artist**: Created the game, draws 100% of creature art by finger on his phone, handles physical prints/packaging, built the legacy `orbtcg.vercel.app` app, and retains emergency veto power over core IP/direction.

---

## Mandatory Rules

### 1. Zero-AI Card Art & Excluded Cards
- **NEVER** generate, alter, or replace creature card illustrations or the `orb` logo/card-back with generative AI. All creature art is 100% hand-drawn by Lakshya.
- **Permanently Excluded Cards:** `Centaur` and `Quetzalcoatlus` were AI-generated/modified and are permanently excluded—never re-add them.

### 2. Git Branch, PR, Sync & Approval Workflow
- **Before every task:** Run `git pull` and read `AGENTS.md`, `PROJECT_CONTEXT.md`, and `HANDOFF.md`.
- **Branching:** Never push directly to `main` during autonomous agent runs. Work on a dedicated branch (`feature/<handle>-...`, `fix/<handle>-...`, `art/<handle>-...`).
- **Verification:** Run `npm run build` and ensure it exits 0 before committing.
- **Pull Requests:** Push the branch and run `gh pr create` with the Multica issue ID (`ORB-X`) in the PR title so Multica auto-links it.
- **Both-Founder Confirmation:** Never merge major architectural changes, alter canonical card stats/rules/IP, change Supabase/Cloudflare/Vercel production settings, or run destructive commands without explicit confirmation from **both** Anirudh and Lakshya (e.g., via Multica issue/PR comments).
- **Never commit secrets** (`.env`, API keys, Supabase service keys, Cloudflare/Discord tokens).
- **After milestones:** Update `HANDOFF.md` with what changed and what remains.
