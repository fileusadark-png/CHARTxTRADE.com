# TradeX Pro — Cloudflare Edition

A standalone paper-trading dashboard packaged for **Cloudflare Workers + Workers Static Assets + D1**. It does not use Render, Railway, Express, Socket.IO, or a separate PostgreSQL server.

## Important data-feed limitations

- Crypto symbols use Binance public REST endpoints. The browser polls quotes every 5 seconds; this Cloudflare Worker build does not claim a persistent exchange WebSocket connection.
- Other instruments use Twelve Data REST endpoints. Set `TWELVE_DATA_API_KEY` as a Worker secret. Actual availability, real-time vs delayed status, and symbol support depend on Twelve Data's plan and exchange permissions.
- Indian exchange real-time data may require a paid licensed feed. If Twelve Data cannot provide a symbol, the UI reports the provider error rather than inventing candles/prices.
- The current paper-account implementation persists one anonymous demo account per browser-generated ID in D1. It is not an authenticated multi-user brokerage account.
- Limit orders are recorded as pending. This build does not yet implement limit-order trigger execution; do not treat pending limit orders as filled.
- SL/TP checks run when a market quote is polled. They are simulated, not guaranteed exchange fills.

## 1. Prerequisites

- Node.js 20+
- Cloudflare account
- Wrangler CLI (installed by this project's dev dependency)
- Twelve Data API key for non-crypto instruments (optional until you use those markets)

## 2. Install and build

```bash
npm install
npm run build
```

## 3. Create the D1 database

```bash
npx wrangler login
npx wrangler d1 create tradex-pro-db
```

Copy the returned `database_id` into `wrangler.toml`, replacing `REPLACE_WITH_YOUR_D1_DATABASE_ID`.

Apply the schema:

```bash
npx wrangler d1 execute tradex-pro-db --remote --file=./schema.sql
```

For local development, use `--local` instead of `--remote`.

## 4. Configure provider secret

```bash
npx wrangler secret put TWELVE_DATA_API_KEY
```

Paste your API key when prompted. Never put provider keys in frontend source code or commit them to Git.

## 5. Deploy

```bash
npm run deploy
```

Wrangler will upload the Worker and the built `dist/` static frontend. It will print your `workers.dev` URL. Open that URL.

## 6. Local development

Terminal 1:

```bash
npm run dev
```

Terminal 2 (after D1 is created and `wrangler.toml` has the database ID):

```bash
npx wrangler dev
```

The Vite dev server proxies `/api` to `http://127.0.0.1:8787`. Open the Vite URL printed in terminal 1.

## Project layout

- `client/` — React dashboard and Lightweight Charts
- `worker/index.js` — Cloudflare Worker API and provider integration
- `schema.sql` — D1 schema
- `wrangler.toml` — Worker, static assets, and D1 binding

## API endpoints

- `GET /api/health`
- `GET /api/markets`
- `GET /api/candles?symbol=BTCUSDT&tf=5m`
- `GET /api/quote/BTCUSDT`
- `GET /api/paper`
- `POST /api/paper/orders`
- `POST /api/paper/positions/:id/close`
- `POST /api/paper/reset`

Paper endpoints use an `x-account-id` header generated and stored in the browser. The account ID is not an authentication mechanism; add Cloudflare Access or proper user authentication before exposing personal accounts publicly.
