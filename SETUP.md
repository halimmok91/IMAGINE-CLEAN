# Imagine Studio — share build

Client-server image & video generation studio for Vercel. No build step.

## What's sanitized

This copy has all upstream provider identity removed. The 5 provider slots
(A–E) are generic: you plug in any OpenAI-compatible relay/relay-aggregator
you have. Model ids AND display names are generic placeholders (slot-a-image,
slot-b-image-2k, slot-d-video, ...). Rename the display names and set the
upstream model ids in api/_lib/handler.js + app.js to whatever your
providers expect. Search for SLOT_ to find every knob.

## Deploy

1. Push this folder to a new GitHub repo, keep `api/` and `vendor/` as folders.
2. Vercel: Add New → Project → Import. Framework preset **Other**, no build
   command, no output dir.
3. Settings → Environment Variables — per slot:

   | Var | Meaning |
   |---|---|
   | `SLOT_A_BASE` / `SLOT_A_KEY` / `SLOT_A_MODEL_ID` | image provider A (OpenAI images API shape, per-call) |
   | `SLOT_B_BASE` / `SLOT_B_KEY` + `SLOT_B_MODEL_1K/_2K/_4K` | image provider B (b64 JSON shape) |
   | `SLOT_C_BASE` / `SLOT_C_KEY` / `SLOT_C_MODEL_ID` / `SLOT_C_PRO_MODEL_ID` | image provider C (JSON refs, idempotency-key) |
   | `SLOT_D_BASE` / `SLOT_D_KEY` / `SLOT_D_MODEL_ID` | video provider D (async POST /v1/videos + poll) |
   | `SLOT_E_BASE` / `SLOT_E_KEY` | video provider E (video.v1 envelope) |

   Bases are the provider's root URL (no trailing slash). Model ids are the
   exact strings your provider expects in the `model` field.
4. Redeploy. Open the URL. Users add their key in Settings — server keys are
   never a fallback for visitors.

## Self-check

`node leak-check.js` runs a routing/leak test with mock upstreams on ports
3001–3005 (see the top of the file). It asserts no provider identity leaks
into client responses.

## Notes

- `api/_lib/handler.js` is the shared handler; underscore dirs inside `api/`
  are never served. **Do not move it to the repo root.**
- Gallery folders, tags, prompt history and the 3-day download reminder are
  client-side (localStorage/IndexedDB).
- This build excludes the admin key-issuing/quota/usage-ledger feature.
