# Yakul Agro Management (invoice + distributor + dues app)

Single-page PWA: `index.html` (everything, incl. inlined html2pdf), `sw.js` (offline cache), manifest + icons.

## Data
Local-first. Browser localStorage keys: inv_hist (invoices), inv_pay (payments), inv_cat (products), inv_dist (distributors), inv_set (company), inv_next.
Live sync: Firebase Realtime Database over REST + Server-Sent Events (no SDK). Tree: invoices/, payments/, products/, distributors/, settings/main, counter.
Sync = 3-way reconcile per entity (local vs last-synced hash in `fb_base` vs cloud). Cloud wins on conflict. Offline edits are pushed on reconnect.
Invoice numbers come from server counter (`counter` with `.sv increment`). Offline fallback = local next number (duplicates possible but nothing is overwritten: invoices are keyed by unique `_id`).
Login (optional): Firebase Auth email/password via REST; Web API Key in `FB_KEY` const or Settings -> advanced (`fb_key`). Rules for login mode: `{"rules":{".read":"auth != null",".write":"auth != null"}}`.
Safety: if cloud suddenly loses >5 entities the app restores the cloud from local instead of deleting local data.

## Editing rules
- Bump the cache name `V` in sw.js on every release.
- Bengali UI. Keep CSV backup (Settings) working: rows #PRODUCT/#DIST/#PAY plus invoice rows.
