# 받침 5200 — Batchim core vocabulary (PWA)

5200 core Korean words as an installable, offline spaced-repetition flashcard deck.

```
index.html      the entire app (cards embedded)
manifest.json   install metadata
sw.js           service worker (offline cache)
icons/          192 / 512 / maskable / apple-touch
```

## Deploy
Serve this folder from any static host over HTTPS (or localhost) — service workers need a secure context.
Same options as the patterns app: Tailscale Serve, Caddy/nginx, GitHub Pages, Netlify.

## Install
- iPhone/iPad: Safari → Share → Add to Home Screen
- Android: Chrome → menu → Install app

## Using it
- Learn: tap the card (or Show answer), then grade Again / Hard / Good / Easy (SM-2-style intervals).
  Pick a deck at the top: all cards, a TOPIK level, or a single theme. Undo reverts your last answer.
- Browse: search by Korean, romanization or English; filter by level or theme.
- Stats: new-cards-per-day, reverse (EN → KO) cards, auto-play audio, export/import progress.
- Audio uses your phone's built-in Korean text-to-speech voice.
- Desktop keys: Space/Enter reveal, 1-4 grade, U undo.

## Updating
Replace index.html and bump VERSION in sw.js (bc5200-v1 → bc5200-v2).
Progress lives in each device's localStorage; use Stats → Export/Import to move or back it up.
