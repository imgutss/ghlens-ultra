# Deploy safety — production must never regress

Production (`ghlens-ultra` Worker) runs the bundle in `src/worker.bundle.js`.
`wrangler.jsonc` points `main` at that file, so `wrangler deploy` from this
repo reproduces production exactly (rich repo overview, skills section,
colored buttons, announcement pagination, Gemini key pool, mini app).

Rules:

1. Never point `main` back to `src/index.ts` — that is the old build and
   deploying it wipes the features above (this happened on 2026-12-31).
2. Secrets are Worker secrets only; this repo contains secret *names* only
   (listed at the bottom of `wrangler.jsonc`), never values.
3. After any production change, re-sync `src/worker.bundle.js` from the
   deployed Worker in the same session.
4. A watchdog checks the deployed bundle's feature markers every 30 minutes
   and automatically restores the last healthy bundle if they disappear.
