# Gamify Playtest Site — deploy & share

A **static** demo (no backend, no API key, no cost). Your friend plays the sample games and leaves feedback. Deploy the **entire `playtest-site/` folder** to any static host at the domain root, then send the link.

## What's in here
```
playtest-site/
  index.html                 ← the landing page (games grid + feedback survey)
  app/                        ← the game renderers (self-contained, vanilla JS)
    checkpoint-games.html     (9 game feels share this one)
    conveyor-belt.html
    card-match.html
    timeline-order.html
    memory-grid.html
    crossword-fill.html
    examples/games.json       ← the 16 sample games the page loads
```
Feedback goes to **najaysn@gmail.com** via the “Email my feedback” button (change `FEEDBACK_EMAIL` near the top of the `<script>` in `index.html` to redirect it).

## Fastest way — Netlify Drop (no account needed to start)
1. Go to **https://app.netlify.com/drop**
2. Drag the whole **`playtest-site`** folder onto the page.
3. It uploads and gives you a live URL like `https://random-name.netlify.app` — send that to your friend.
4. (Optional) Make a free Netlify account to keep the link permanent and rename it.

## Vercel (if you prefer)
1. Install once: `npm i -g vercel`
2. In a terminal: `cd "playtest-site"` then `vercel` — follow the prompts (accept defaults). It deploys the folder and prints a URL.
3. `vercel --prod` to promote it to a stable production URL.

## GitHub Pages (if the vault is on GitHub)
1. Copy `playtest-site/` into a repo (or use it as the repo root).
2. Repo → Settings → Pages → Deploy from branch → pick the branch and the folder.
3. Your link is `https://<you>.github.io/<repo>/` — because Pages serves from a sub-path, this is the one case where you'd want to test the “‹ Menu” back button; if it misbehaves, prefer Netlify/Vercel (which serve at the root).

## Notes
- **Deploy at the domain root.** The renderers' “‹ Menu” link points to `/`. Netlify Drop and Vercel both serve at the root, so it just works.
- **It's fully static** — opening `index.html` directly from your file system (double-click) will NOT load the games, because browsers block `fetch()` of local files. Use one of the hosts above (or run `python3 -m http.server` inside `playtest-site/` to preview locally at http://localhost:8000).
- **Refreshing the games:** if you edit any renderer in the main `app/` folder later, re-copy it into `playtest-site/app/` before re-deploying (this folder is a snapshot).
- Want your friend to upload their **own** worksheet and get live AI games? That's the separate live deploy — see **`DEPLOY-LIVE.md`** in the vault root.
