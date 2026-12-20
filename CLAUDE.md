# Travel-Guide — project notes for Claude

Static travel-guide website. **Push to `main` → Netlify auto-deploys** (~1 min) to
**https://julytravelplan.netlify.app**. No build step; the repo root is served as-is.

## What's here
- `index.html` — the Japan guide ("Neon & Nirvana"), served at `/`.
- `europe/index.html` — a **standalone** Europe trip itinerary (Berlin · Prague · Vienna · Budapest · Barcelona, 25 Dec 2026–6 Jan 2027), served at `/europe/`. Self-contained: inline CSS/JS, Google Fonts, a city **tab** layout, light/dark toggle, a localStorage checklist, and a copy-path button. It is a full HTML document (its own `<!doctype>`/`<head>`).
- `europe/img/*.jpg` — self-hosted city photos used by the Europe page. **Self-host images (don't hotlink);** fetch from Wikimedia and commit into this folder.
- `images/` — Japan guide images. `trip-docs-kx84q/` — a noindexed docs page. `_headers` — Netlify headers (noindex rules).

## How to edit
1. Edit the HTML file.
2. `git add -A && git commit -m "..." && git push` (gh CLI is the credential helper).
3. Verify live: `curl -s https://julytravelplan.netlify.app/europe/ | grep <marker>`.

Keep each page a single self-contained HTML file. Validate HTML parses before pushing.

## Europe page specifics
- Tabs: Plan · Berlin · Prague · Vienna · Budapest · Barcelona · Prep. Each city tab has a photo + Party / Eat & drink / Do (bookable) blocks + the day flow. The **Prep** tab holds the to-book checklist, budget, pack list, and docs.
- It's also mirrored as a **private Claude Artifact** (`claude.ai/artifact/GjnexxwcSCR1kRiKaKkiGt`). If you change `europe/index.html`, the artifact is a separate copy — re-publish it too if you want both in sync.
- To tick items off / mark bookings confirmed, edit the relevant checklist `<li>` or day card, then push.

## Current status (late Dec 2026)
Trip is booked (flights, WeRoad Prague/Vienna/Budapest tour, visa). Open items the page tracks on the Prep tab: Berlin hotel, BUD→BCN flight (3 Jan), Berlin→Prague train (28 Dec), Sagrada/Park Güell tickets, Reichstag slot, Sparty + Vienna NYE tickets. Update the page as these get confirmed.
