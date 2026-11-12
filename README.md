# Theologie

Live: https://theologie.bbss.to (custom domain, canonical) · also https://theologie.ecodorpgezocht.workers.dev  (Cloudflare Worker `theologie`, KV binding `KV`, Dutch UI)

Pages: `/` (newest first, search box), `/archief?pagina=N` (grouped by date, 25 per page).
Each item has a **Verdiep dit onderwerp** button (public deepdive request).

Token: set the Worker secret with `npx wrangler secret put TOKEN`. Never commit the token. For local calls you can put `TOKEN=...` in a gitignored `.dev.vars` file.

## Endpoints
| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | /api/items | – | all items (JSON, newest first) |
| POST | /api/items | Bearer | add items (JSON array of {title,url,source,date,summary}); dedup by url |
| DELETE | /api/items?url=URL | Bearer | remove item (+ its deepdives) |
| GET | /api/search?q=TERM | – | search title/summary/source |
| GET | /api/today | – | items dated today (Europe/Amsterdam) |
| POST | /api/deepdive | – (5 per 10 min per IP) | {url,title} → open request |
| GET | /api/deepdive?status=open | Bearer | list requests (open/done) |
| POST | /api/deepdive/answer | Bearer | {id,html} → status done, answer shown under item |

## curl
```bash
# TOKEN comes from `npx wrangler secret put TOKEN` or a local .dev.vars file
curl -X POST https://theologie.ecodorpgezocht.workers.dev/api/items -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '[{"title":"Titel","url":"https://voorbeeld.nl/artikel","source":"Bron","date":"2026-10-14","summary":"Korte samenvatting"}]'
curl "https://theologie.ecodorpgezocht.workers.dev/api/search?q=woord"
curl https://theologie.ecodorpgezocht.workers.dev/api/today
curl -X POST https://theologie.ecodorpgezocht.workers.dev/api/deepdive -H 'Content-Type: application/json' -d '{"url":"https://voorbeeld.nl/artikel","title":"Titel"}'
curl "https://theologie.ecodorpgezocht.workers.dev/api/deepdive?status=open" -H "Authorization: Bearer $TOKEN"
curl -X POST https://theologie.ecodorpgezocht.workers.dev/api/deepdive/answer -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"id":"<id>","html":"<p>Uitleg…</p>"}'
curl -X DELETE "https://theologie.ecodorpgezocht.workers.dev/api/items?url=https://voorbeeld.nl/artikel" -H "Authorization: Bearer $TOKEN"
```
Note: KV is eventually consistent; changes can take up to ~60 s to show everywhere.

## Deploy
`npx wrangler kv namespace create KV` (or use the existing id), `npx wrangler secret put TOKEN`, `npx wrangler deploy`.

## SEO
`/robots.txt` and `/sitemap.xml` point to https://theologie.bbss.to; `/` and `/archief` carry `<link rel=canonical>` to the bbss.to URL. The API keeps working on both hosts.
