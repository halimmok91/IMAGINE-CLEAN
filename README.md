# Imagine Studio

A single-page studio for AI image & video generation, deployed as a Vercel
serverless app. No build step — static frontend plus a Node API handler.

![deploy](https://img.shields.io/badge/deploy-Vercel-black)

## Features

- **Image generation** across multiple provider slots, with reference-image
  support (multipart edits, JSON refs), per-model aspect ratios up to 4K.
- **Video generation** — async task create + poll, multiple durations and
  resolutions including HD.
- **Prompt studio** — style presets, lighting presets, prompt history,
  negative prompt.
- **Gallery** — download all, folders per project (create, rename, delete,
  move items, multi-select bulk move, generate-inside-folder), tags.
- **Settings** — per-user API key, kept client-side; the server never falls
  back to a built-in key for visitors.
- 3-day download reminder with contact-admin links; dark Fraunces/Inter UI.

## Quick start

1. Clone this repo.
2. Deploy to Vercel (Framework preset **Other**, no build command).
3. Set environment variables — five provider slots, each with `_BASE`,
   `_KEY` and model-id vars. Any OpenAI-compatible image/video relay works.
   See [SETUP.md](SETUP.md) for the full variable table.
4. Redeploy, open the URL, paste your key in Settings, generate.

## Project layout

```
index.html / app.js / styles.css / revamp.js   frontend (vanilla, no build)
api/                                           Vercel serverless functions
  index.js                                     entry (routes to _lib/handler)
  _lib/handler.js                              shared handler — all routing
vendor/                                        bundled three.js (background)
leak-check.js                                  mock-upstream self-check
SETUP.md                                       deploy + env var details
```

`api/_lib/` is never served directly — the underscore keeps it private. Don't
move `handler.js` to the repo root.

## Self-check

```bash
node leak-check.js
```

Spins up five mock upstreams on ports 3001–3005 and asserts routing,
request shapes and that no provider identity leaks into client responses.

## Customizing

All provider/model knobs live behind `SLOT_*` environment variables and the
`SLOT_` placeholders in `api/_lib/handler.js`. Search for `SLOT_` to find
every switch: bases, keys, and the upstream model id each slot sends.

## Notes

- Gallery folders, tags and history are client-side
  (localStorage/IndexedDB) — they don't sync across devices.
- This build is generation-only: no admin key management, quotas, or usage
  ledger.
