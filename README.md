# Tiger 2D — D1 prototype
No KV, Durable Objects or external market API. Manual/admin results are labeled. Live market fields remain empty until an API is connected.

1. npm install
2. npx wrangler d1 create tiger-2d-db
3. Replace database_id in wrangler.jsonc with the returned ID. Set a separate Turnstile site key.
4. npx wrangler d1 execute tiger-2d-db --remote --file=schema.sql
5. npx wrangler secret put ADMIN_PASSWORD
6. npx wrangler secret put TURNSTILE_SECRET
7. npx wrangler deploy

User /app; Admin /admin; History /history. Cron runs every minute; public polling also checks schedules. Exact-second publishing is not guaranteed. D1 stores existing state/history/log records in a keyed SQL table. Staging and concurrent-request testing are required before production. UI remains the V1 approximation; real viewer count is not implemented.

Crypto update: public Binance ETHUSDT ticker, price and 24h base volume, indicative derived number only. Admin results remain separately labeled. Cron disabled for free account limit; request-driven maintenance only.
