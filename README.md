# HS Vendor Support Tool

Arabic-first (RTL) vendor-support suite for HungerStation partners: macro/case library, menu studio (Excel/PDF import), AI triage, voice engine, and a companion browser extension (`hs-support-extension.zip`).

## Run locally
```bash
./start_server.sh
# or: python3 -m http.server 8000
```
Open `index.html`. Runtime files that must ship with the page: `styles.css`, `ai_smart_support.js`, `knowledge_base.json`, `omar_real_ground_truth_memory.json`, `manifest.webmanifest`, `sw.js`, `chat.html`.

## Deploy
- Surge: GitHub Actions (`.github/workflows/deploy.yml`) on push to `main`. `.surgeignore` controls what ships.
- Firebase Hosting: `firebase.json` (`ignore` controls what ships).
- `api/triage.js` is a serverless function; `api_proxy/worker.js` is a Cloudflare Worker. Neither is static hosting content.
- API keys come from environment variables / user settings, never from this repo.

## Notes
- The `*.py` files in the root are one-off upgrade/migration scripts, not runtime code; they are excluded from deploys.
- See `docs/REFACTOR_PLAN.md` for the staged cleanup plan.
