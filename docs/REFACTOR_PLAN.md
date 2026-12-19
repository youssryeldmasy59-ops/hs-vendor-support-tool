# Refactor Plan — hs-vendor-support-tool

Measured 2026-12-19: `index.html` 2.24MB / 23,864 lines (gzip ~421KB), 8 inline scripts,
2,225 inline `style=`, 442 `onclick=`, 156 `innerHTML`, 25 duplicated element IDs
(whole UI blocks duplicated, e.g. `casesContainer` at two locations), 393 buttons / 0 `aria-label`.
No hardcoded keys found; API keys via env/user settings; CORS allowlists present.

## Phase 0 — shipped in the quick-wins PR
- Deploy hygiene: Firebase/Surge no longer publish `*.py`, the extension zip, `kb_data.json`,
  `api/`, `api_proxy/`, docs. Surge exceptions fixed so `ai_smart_support.js`,
  `knowledge_base.json`, and `omar_real_ground_truth_memory.json` actually ship.
- Heavy CDN libs (xlsx/jszip/pdf.js) lazy-load on idle/first interaction instead of blocking.
- Buttons get `aria-label` from their text; missing `img alt` fixed. README added.

## Phase 1 — correctness & security (no visual change)
Status 2026-12-19: duplicate-ID item re-audited — 0 duplicate IDs in static HTML; the 25
textual repeats live in JS template strings that replace the static block, or in mutually
exclusive branches. CI now guards static duplicates. `escapeHtml()` added and applied to
user/KB-derived innerHTML interpolations; SRI hashes pinned on all three CDN libs.
Resolved 2026-12-19: exemplars anonymized — orderId, vendorId, storeName, agentName,
timestamp and portalValidations dropped (matching only needs ticketSubject/ticketQuery/
matchedCaseId/sentReply), emails and 6+ digit numbers scrubbed from remaining text.
The file stays client-fetched by design, now without identifiers.
1. De-duplicate UI blocks: find which copy of each duplicated ID is live, delete or rename the
   other, add a CI check that fails on duplicate IDs.
2. XSS: add `escapeHtml()` and route every `innerHTML` that interpolates vendor/customer text
   through it (or `textContent`). Audit all 156 sites; keep intentional HTML templates allowlisted.
3. Data exposure decision: `omar_real_ground_truth_memory.json` and `knowledge_base.json` are
   fetched client-side, so they are public by design. Confirm nothing in them is private, or move
   seeding behind `api/triage.js` with auth.
4. Add SRI hashes to CDN scripts (or self-host pinned copies) and a CSP header on the host.

## Phase 2 — structure
5. Split `index.html`: extract inline scripts to `js/` modules (macros, menu-studio, triage,
   voice), inline styles to `styles.css` classes. Target: HTML < 300KB.
6. Replace `onclick=` with `addEventListener` + event delegation (enables CSP without unsafe-inline).
7. Single source of truth for KB data: `kb_data.json` (512KB, currently unreferenced) vs the
   embedded copy vs `knowledge_base.json` — keep one, generate the rest at build time.
8. Remove or wire up dead files: `engine_11_features.js`, `bilingual_voice_engine.js`
   (not loaded by index.html), 18 root `*.py` upgrade scripts → move to `tools/` or archive branch.

## Phase 3 — quality gates
9. Smoke tests (Playwright): page loads, macro copy works, menu Excel import parses a fixture,
   triage mock responds. Run in CI before Surge deploy.
10. Service worker: version cache from build hash instead of manual `v43`; stale-while-revalidate
    for static assets instead of purge-all on activate.
11. Accessibility pass: focus states, contrast on glassmorphism, keyboard path for macro search.
12. Performance budget in CI: fail if index.html gzip grows past budget; lazy-load menu studio code.
