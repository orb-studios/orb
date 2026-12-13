# PROJECT_CONTEXT.md — Orb Studios

## 1. Studio, Branding & Governance
- **Studio & Game:** **Orb Studios** (two-person indie team in India) building **`orb`** (stylized lowercase in the red cloud logo) / **Orb TCG** (written title, SEO, socials).
- **Origins:** Started in late 2025 / early 2026 as **"CARDs 2.0"** by Lakshya, rebuilt by Lakshya into the working browser game **`orbtcg.vercel.app`**, and formally rebranded to **orb / Orb Studios** in September 2026 when Anirudh and Lakshya partnered 50/50.
- **Operating Model:** **₹0.00 / $0.00** zero-cost indie model (free tiers only: Vercel, GitHub, Supabase Free Tier, Cloudflare Workers/KV, Groq).
- **Visual Identity:** Unified hand-drawn red cloud `orb` logo + symmetrical card back. Neo-brutalist retro-arcade aesthetic (`#FF0B0B` red, `#FFFDF4` cream/off-white, `#FFD900` yellow, `#111110` ink borders, hard drop shadows, pixel display fonts, thick comic outlines). Tasteful Japanese micro-accents on the website UI are fine; cards themselves use bold English lettering only.
- **Founders & Roles:**
  - **Anirudh Gupta** (`anonspud` / `AnAnonymousPotato`, `anirudhkgupta57@gmail.com`) — **Co-Founder & Tech Lead**: Web engineering, architecture, cloud/DB/bot infrastructure, GitHub & Vercel ops, PR reviews.
  - **Lakshya Singh** (`ganu` / `lakshyare`) — **Co-Founder, Original Creator & Lead Artist**: Original game creator, draws 100% of creature art by finger on his phone, handles physical prints/packaging, built `orbtcg.vercel.app` solo with AI, and retains **emergency veto power** over core IP/direction.
- **Partnership & Code of Conduct:**
  - 50/50 equal partnership (if physical cards/merch are ever sold, verified production/hosting costs are reimbursed first, then net profit is split 50/50).
  - Never make ORB the punchline (no destructive pranks, joke deletions, or broken builds).
  - Casual chat stays on WhatsApp; structured dev tasks, issues, and PRs happen in **Multica** (and Discord Private HQ once configured).

---

## 2. Repositories, Domains & Infrastructure
- **Official Website (`orb-studios/orb`):** `https://orbstudios.vercel.app` (Vercel project `orbstudios`).
- **Legacy Working Game (`lakshyare/orb`):** `https://orbtcg.vercel.app` — active reference app built single-handedly by Lakshya. Kept live while `/gallery`, `/shop`, and `/arena` are rebuilt in `orb-studios/orb`, then replaced with a `<meta http-equiv="refresh" content="0; url=https://orbstudios.vercel.app" />` redirect.
- **Discord Bot (`../discord-bot/`):** Zero-dependency Cloudflare Worker (`OrbStudiosBot v2.2`) at `https://discord-orbstudiosbot.anonymouspotato.workers.dev` (App ID `1555997985589170236`, Private HQ Guild ID `1555999266986659970`, Cloudflare KV `ORB_KNOWLEDGE` ID `9d310629a1a54fe2abe7416f1b445716`, Groq LLM) with `/card`, `/roster`, `/flip`, and `/ask`.
- **Supabase:** Project `Orb Studios` (`qmmchgkamlqzwxxwqnyz`), region `ap-south-1` (Mumbai, India), `https://qmmchgkamlqzwxxwqnyz.supabase.co`. Kept alive by `public._keepalive` + `public.ping_keepalive()` RPC triggered twice daily (`0 4,16 * * *`) via `.github/workflows/supabase-keepalive.yml`.
- **Archived Legacy Prototype (`../legacy-cards-2.0/`):** Local visual reference only (`CARDs-2-0/CARDs-2-0.github.io` was deleted on GitHub).
- **Local CLIs:** `vercel` and `wrangler` installed globally.

---

## 3. Tech Stack & Target Game Platform
- **Frontend Stack:** **Vite 7 + React 19 + TypeScript + Tailwind CSS v4** SPA (explicitly chosen over Next.js for zero-latency client-side gameplay), `lucide-react`, native Web Audio API (`src/utils/sound.ts`).
- **What Is Built in `orb`:**
  - Landing page (`src/pages/Landing.tsx`): Hero with floating cards & stats ticket, Manifesto, 7 Elements, 16-card Starter Deck 01 grid + modal, 32-review Wall of Love carousel (imported from `orbtcg.vercel.app`), Mystery Pack gacha, and Web Audio sound toggle.
  - Play placeholder (`src/pages/Play.tsx`): CRT "Under Construction" screen linking out to `orbtcg.vercel.app`.
- **Target Game Features to Rebuild from `orbtcg.vercel.app`:**
  - **Gallery (`/gallery`):** `7×3` elemental grid + `4×13` (52-card) compact collector mode, filters, 3D tilt & glare, 180° flip to card back.
  - **Shop (`/shop` — "orb Market"):** Shopkeeper banter, Standard (100G, 3 cards) & Epic (500G) packs with drag-to-tear foil animation, cosmetic sleeves, and Card Scuffing easter egg (cards scuff after 30 matches unless sleeved, inspectable via `Shift + S`).
  - **Economy & Profile:** Gold, 7-day login streak (Free Epic Pack), Daily Lucky Wheel, Quests, Duelist License card (win-rate, last 5 form, achievements, Gauntlet best).
  - **Arena (`/arena`):** 9-card decks, up to 9 rounds, 3D coin toss, draw 2 on Turn 1 + 1/turn, HP vs DMG stat clashes, high-stakes ante card wagers, Normal Bot (Easy/Normal/Hard/Nightmare), Draft Mode, endless Gauntlet Mode, and Supabase Realtime 6-char room code PvP.

---

## 4. Canonical Orb TCG Math & Card Roster
- **Set Structure:** **45 Base Cards + 7 Secret Full Arts = 52 Cards Total** (`4 × 13` grid), added continuously with **no seasonal set breaks**.
  - **24 Commons** (4 per element except Plasma; **Brown** ribbon) — **450–500 BST** (`HP + DMG`)
  - **14 Epics** (2 per element; **Pink** ribbon) — **500–600 BST**
  - **7 Legendaries** (1 per element; **Gold/Yellow** ribbon) — **650–700 BST**
  - **7 Secret Full Arts** (`#46–#52`, 1 per element, borderless, hidden behind chains/locks until pulled) — **700–750 BST**
- **7 Elements:** **Grass** (Green), **Fire** (Red), **Water** (Blue), **Air** (Gray), **Phantom** (Purple), **Magic** (Magenta), **Plasma** (Orange — **0 Commons**, 2 Epics + 1 Legendary + 1 Secret).
- **Card Anatomy:** Header (`~ NAME ~` + `X/45`) → Hand-drawn art window → Footer stone slab (Element Orb + English Element + Heart `HP` + Flame `DMG`) → Rarity signature ribbon (`★ - GANU - ★`).
- **Official Spellings & Exclusions:** `Cracken` (with a `c`), `Peacock` (one word). `Centaur` and `Quetzalcoatlus` were AI-generated/modified and are permanently excluded.
- **Cards Currently in `orb/public/cards/` (16 cards — note: Lakshya has also drawn a few newer cards not yet added to the repo):**

| # | Card | Element | Rarity | HP | DMG | BST | File | Art & Polish Notes |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :--- | :--- |
| 01/45 | Skeleton | Grass | Common | 250 | 250 | 500 | `skeleton.jpg` | 1st drawn, mascot; needs polish/possible Epic upgrade |
| 05/45 | Gorilla | Grass | Epic | 340 | 250 | 590 | `gorilla.jpg` | 14th drawn; solid, minor gray face tweak optional |
| 07/45 | Anaconda | Grass | Legendary | 350 | 300 | 650 | `anaconda.jpg` | 8th drawn, flagship Legendary; needs background separation |
| 08/45 | Dragon | Fire | Common | 150 | 300 | 450 | `dragon.jpg` | 2nd drawn, glass cannon; needs redraw/polish |
| 09/45 | Kirin | Fire | Common | 180 | 290 | 470 | `kirin.jpg` | 9th drawn (suggested by Vandan); needs gradient shading |
| 12/45 | Kangaroo | Fire | Epic | 230 | 320 | 550 | `kangaroo.jpg` | 15th drawn, boxer motif; keep as-is |
| 15/45 | Cracken | Water | Common | 220 | 280 | 500 | `cracken.jpg` | 3rd drawn; intentional `Cracken` spelling, keep as-is |
| 16/45 | Penguin | Water | Common | 270 | 230 | 500 | `penguin.jpg` | 10th drawn; keep as-is |
| 17/45 | Nautilus | Water | Common | 290 | 190 | 480 | `nautilus.jpg` | 16th drawn; keep as-is |
| 22/45 | Bird | Air | Common | 275 | 225 | 500 | `bird.jpg` | 4th drawn; needs slight aura update & clean PNG export |
| 23/45 | Eagle | Air | Epic | 260 | 310 | 570 | `eagle.jpg` | 11th drawn; fix pixelated beak/eye lines |
| 29/45 | Owl | Phantom | Common | 210 | 260 | 470 | `owl.jpg` | 5th drawn; needs modern polish |
| 30/45 | Bat | Phantom | Epic | 265 | 305 | 570 | `bat.jpg` | 12th drawn; Lakshya's personal favorite |
| 36/45 | Golem | Magic | Common | 300 | 210 | 510 | `golem.jpg` | 6th drawn; intentional flat minimalist style |
| 37/45 | Peacock | Magic | Common | 260 | 230 | 490 | `peacock.jpg` | 13th drawn; white peacock (color variant optional) |
| 43/45 | Narwhal | Plasma | Epic | 250 | 325 | 575 | `narwhal.jpg` | 7th drawn; solo Plasma Epic, keep as-is |

- **Pending Asset Exports:** Lossless PNG exports of all cards + transparent PNGs of the red cloud `orb` logo and symmetrical card back.
