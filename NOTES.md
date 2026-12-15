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

## Stock (v76)
- Own tab "স্টক" (`#v-stk`). Products tab shows a status pill per product and a "📦 স্টক" button that opens the stock tab on that product. Dashboard card (`stkScreenHTML`) shows the same statuses.
- Stock entries live in localStorage `inv_stock`: `{id,p,date(dd.mm.yy),q,ty,rmk}`. `ty` is `in` (ক্রয়), `ret` (ফেরত) or `dmg` (নষ্ট/ক্ষতি). Entries without `ty` count as `in`.
- Balance (`stkMeta(name)`) = in − dmg − invoice sales (cancelled invoices `x` are excluded). Nothing is stored for sales; they come from invoice history.
- Product `min` (সতর্ক সীমা) is stored on the product in `inv_cat`. Status: `new` = no stock entry yet, `out` = balance <= 0, `low` = balance <= min, `ok` otherwise.
- Invoice form shows "স্টক X → Y" live per item. `save()` asks for confirmation when a product that has stock entries would go below zero.
- Cloud sync: `stock` is a collection (`COLLS`, `localMaps().stock`, `applyQ` by.stock), keyed by `ek(String(id))` like products. Edits and deletes sync the same way as products.
- Edit: ✎ on a ledger row loads it into the form (`SKE`). Saving updates the same entry (id kept).
- CSV backup: `#STOCK` rows (`date,p,q,pay=ty,rmk`) and product min in the `pamt` column. Import skips an entry that already exists (same product, date, qty, type, remark).
