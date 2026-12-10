# Bitrefill Plugin for SperaxOS

Bitrefill Plugin for SperaxOS is a set of four plugins, written as TypeScript edge API handlers, that lets an AI agent search Bitrefill products and buy gift cards, eSIMs and phone top-ups with crypto. It is built for [plugin.delivery](https://github.com/nirholas/plugin.delivery).

## Quick start

```bash
git clone https://github.com/nirholas/bitrefill-plugin.git
cd bitrefill-plugin
bun install
bun run build   # writes public/index.json from src/*.json
bun run dev     # vercel dev, serves the handlers locally
```

Then call a handler. Credentials travel in the JSON body, exactly as the plugin host sends them (replace `YOUR_API_KEY` with a token from [bitrefill.com/account/developers](https://www.bitrefill.com/account/developers)):

```bash
curl -X POST http://localhost:3000/api/sperax-bitrefill/search \
  -H 'Content-Type: application/json' \
  -d '{"apiKey":"YOUR_API_KEY","q":"amazon","country":"US","limit":5}'
```

## Plugins

| Plugin | Type | Identifier | Description |
|---|---|---|---|
| **Bitrefill** | Default | `sperax-bitrefill` | Full API: search, invoice, orders, eSIMs, deposits |
| **Bitrefill Catalog** | Markdown | `bitrefill-catalog` | Formatted product tables, order reports, receipts |
| **Bitrefill Store** | Standalone | `bitrefill-store` | Interactive full-screen storefront with checkout |
| **Bitrefill API** | OpenAPI | `bitrefill-openapi` | Auto-generated from OpenAPI 3.0 spec |

---

## File Structure

```
src/
  sperax-bitrefill.json       ← Default plugin definition
  bitrefill-catalog.json      ← Markdown plugin definition
  bitrefill-store.json        ← Standalone plugin definition
  bitrefill-openapi.json      ← OpenAPI plugin definition

api/
  _utils.ts                   ← Shared auth + CORS + response helpers
  sperax-bitrefill/
    manifest.ts               ← Manifest handler (served with CORS)
    search.ts                 ← Search products
    product.ts                ← Get product details
    balance.ts                ← Account balance
    invoice.ts                ← Create invoice
    invoice-status.ts         ← Get invoice status
    order.ts                  ← Get order + redemption codes
    orders.ts                 ← List orders
    phone-check.ts            ← Validate phone number
    esims.ts                  ← Purchase / top-up eSIM
    deposit.ts                ← Crypto deposit (Business API)
  bitrefill-catalog/
    manifest.ts               ← Manifest handler
    catalog.ts                ← Formatted product catalog (markdown)
    report.ts                 ← Order history report (markdown)
    receipt.ts                ← Order receipt with redemption codes (markdown)
  bitrefill-store/
    manifest.ts               ← Manifest handler
    app.ts                    ← Serves full standalone HTML storefront
  bitrefill-openapi/
    manifest.ts               ← Manifest handler
    spec.ts                   ← Serves OpenAPI 3.0 spec (inlined, edge-safe)

locales/
  sperax-bitrefill.en-US.json
  bitrefill-catalog.en-US.json
  bitrefill-store.en-US.json
  bitrefill-openapi.en-US.json

scripts/
  build.ts                    ← Generates public/index.json from src/*.json

public/
  index.json                  ← Generated plugin registry (bun run build)

vercel.json                   ← Rewrites + CORS headers
tsconfig.json                 ← TypeScript config (edge-compatible)
```

---

## Plugin 1: Bitrefill (Default): `sperax-bitrefill`

Server-rendered JSON. The AI formats responses naturally.

**10 actions:**

| Action | Endpoint | Description |
|---|---|---|
| `searchProducts` | `/api/sperax-bitrefill/search` | Keyword + country + type filter |
| `getProductDetails` | `/api/sperax-bitrefill/product` | Denominations for any product ID |
| `getAccountBalance` | `/api/sperax-bitrefill/balance` | Current balance |
| `createInvoice` | `/api/sperax-bitrefill/invoice` | Purchase up to 20 products |
| `getInvoice` | `/api/sperax-bitrefill/invoice-status` | Invoice status + payment details |
| `getOrder` | `/api/sperax-bitrefill/order` | Redemption codes, PINs, links |
| `listOrders` | `/api/sperax-bitrefill/orders` | Order history with date filters |
| `checkPhoneNumber` | `/api/sperax-bitrefill/phone-check` | Validate E.164 number, find operators |
| `purchaseESIM` | `/api/sperax-bitrefill/esims` | Buy or top-up eSIM |
| `createDeposit` | `/api/sperax-bitrefill/deposit` | Fund balance via crypto (Business API) |

---

## Plugin 2: Bitrefill Catalog (Markdown): `bitrefill-catalog`

Pre-formatted rich text returned directly, with no AI post-processing.

**3 actions:**

| Action | Endpoint | Output |
|---|---|---|
| `getProductCatalog` | `/api/bitrefill-catalog/catalog` | Markdown table: name, ID, type, country, denominations |
| `getOrderHistoryReport` | `/api/bitrefill-catalog/report` | Order history with status summary |
| `getOrderReceipt` | `/api/bitrefill-catalog/receipt` | Full receipt with redemption code, PIN, instructions |

---

## Plugin 3: Bitrefill Store (Standalone): `bitrefill-store`

Full dark-mode storefront (plain HTML and JavaScript) in an iframe.

**Features:**
- Product search with country + type filters
- Denomination picker (fixed packages + range input)
- Phone number input for top-ups
- Payment method selector (account balance, Bitcoin, Lightning, Ethereum, USDC on Polygon, USDT on Tron, Solana)
- Invoice creation with live payment status
- `postMessage` bridge to notify parent AI frame on purchase

Served by `api/bitrefill-store/app.ts`: a single self-contained HTML file with no build step and no React.

**Settings injection:** reads `API_KEY` / `API_ID` / `API_SECRET` via `postMessage` from plugin host frame, or `?apiKey=` URL param for local testing.

---

## Plugin 4: Bitrefill API (OpenAPI): `bitrefill-openapi`

Auto-generated from a full OpenAPI 3.0 spec, with no custom handlers beyond spec serving.

**Endpoints covered:**

| Group | Endpoints |
|---|---|
| Account | `/ping`, `/accounts/balance`, `/accounts/deposit` |
| Products | `/products`, `/products/search`, `/products/{id}` |
| eSIM Products | `/products/esims`, `/products/esims/{id}` |
| Phone | `/check_phone_number` |
| Invoices | `POST /invoices`, `GET /invoices`, `GET /invoices/{id}` |
| Orders | `GET /orders`, `GET /orders/{id}` |
| eSIMs | `POST /esims`, `GET /esims`, `GET /esims/{id}` |
| Batches | `POST /brgc-batches`, `GET /brgc-batches`, `GET /brgc-batches/{id}` |
| Affiliate | `GET /commissions` |

Spec handler: [`api/bitrefill-openapi/spec.ts`](api/bitrefill-openapi/spec.ts) (edge-safe, inlined, no dynamic imports). It is served at `/api/bitrefill-openapi/spec` on whichever host runs this project.

> The previous public host, `plugin.delivery`, currently returns HTTP 402 while hosting is being migrated. Until the new host is live, read the spec from the source file above or run the project locally with `bun run dev`.

---

## Authentication

All plugins support two auth modes via plugin settings:

| Setting | Type | Description |
|---|---|---|
| `apiKey` | password | Personal API Bearer token |
| `apiId` | string | Business/Affiliate API ID |
| `apiSecret` | password | Business/Affiliate API Secret |

Get credentials at [bitrefill.com/account/developers](https://www.bitrefill.com/account/developers).

---

## Architecture

All API handlers use `api/_utils.ts` for:
- `getAuthHeader()`: supports both Bearer (Personal) and Basic (Business/Affiliate)
- `handleOptions()`: CORS preflight (`OPTIONS` → 204)
- `jsonResponse()` / `errorResponse()` / `markdownResponse()`: consistent response format with CORS headers
- All handlers run on Vercel Edge Runtime

---

## Adding to plugin.delivery

Copy these files into [nirholas/plugin.delivery](https://github.com/nirholas/plugin.delivery):
- `src/sperax-bitrefill.json` → `src/sperax-bitrefill.json`
- `src/bitrefill-catalog.json` → `src/bitrefill-catalog.json`
- `src/bitrefill-store.json` → `src/bitrefill-store.json`
- `src/bitrefill-openapi.json` → `src/bitrefill-openapi.json`
- `api/sperax-bitrefill/` → `api/sperax-bitrefill/`
- `api/bitrefill-catalog/` → `api/bitrefill-catalog/`
- `api/bitrefill-store/` → `api/bitrefill-store/`
- `api/bitrefill-openapi/` → `api/bitrefill-openapi/`
- `api/_utils.ts` → `api/_utils.ts` (or merge with existing utils)
- `locales/sperax-bitrefill.en-US.json` → `locales/`
- All other `locales/bitrefill-*.en-US.json` → `locales/`

---

## Wiring an agent to these plugins

This repository ships the four plugins only, so no agent definition is included here.
To let an agent use them, add the plugin identifier to the agent's `plugins` array in
whichever agent repository the agent lives in:

```json
{
  "plugins": ["sperax-bitrefill"]
}
```

Use `bitrefill-catalog`, `bitrefill-store`, or `bitrefill-openapi` instead of (or
alongside) `sperax-bitrefill` depending on which plugin type the agent should call.

---

## Development

```bash
bun install
bun run build      # Regenerate public/index.json from src/*.json
bun run dev        # Vercel local dev server
bun run format     # Format all JSON files
bun run lint       # tsc --noEmit type check
bun run deploy     # Deploy to Vercel production
```

`bun run build` is the only build step. It reads every plugin definition in
`src/` and writes the discovery registry to `public/index.json`. CI runs it on
every push and fails if the file is not produced, so re-run it whenever you add
or edit a plugin definition.

## FAQ

### What does the Bitrefill plugin for SperaxOS do?

It exposes the Bitrefill API to an AI agent. The default plugin (`sperax-bitrefill`) has 10 actions: search products, read product details, check the account balance, create and read invoices, fetch orders and redemption codes, validate phone numbers, buy or top up eSIMs, and create a crypto deposit. The other three plugin types present the same service as markdown reports, a standalone storefront, and an OpenAPI spec.

### Which Bitrefill credentials do I need?

Either a Personal API token (`apiKey`, sent as a Bearer token) or a Business/Affiliate `apiId` plus `apiSecret` (sent as Basic auth). Create them at [bitrefill.com/account/developers](https://www.bitrefill.com/account/developers). Each handler reads them from the request body and forwards them to `https://api.bitrefill.com/v2`. The handlers keep no state and have no database.

### Which payment methods does the storefront offer?

Account balance, Bitcoin, Lightning, Ethereum, USDC (Polygon), USDT (Tron) and Solana. The `createDeposit` action funds a Business API balance in USD, EUR or BTC.

### How many items can one invoice hold?

Up to 20 products. The invoice handler rejects larger requests with an error.

### Where is the plugin hosted?

Nowhere by default. The manifests build their URLs from the `PLUGIN_DOMAIN` environment variable (see `.env.example`), which falls back to `https://plugin.delivery`. That host currently returns HTTP 402, so deploy the handlers to your own Vercel project and set `PLUGIN_DOMAIN` to its URL, or run them locally with `bun run dev`.

### Can I call the handlers without SperaxOS?

Yes. Each handler is a standard `Request` to `Response` function that runs on Vercel's Edge Runtime, so you can POST JSON to it directly as in the quick start. `api/bitrefill-openapi/spec.ts` serves an OpenAPI 3.0 description of the underlying Bitrefill API.

### Can I use this code in my own project?

Not without permission. The LICENSE is "All rights reserved", so contact the owner before copying or redistributing it.

## API Reference

Full Bitrefill API docs: [docs.bitrefill.com/docs](https://docs.bitrefill.com/docs/)

## License

All rights reserved. See [LICENSE](LICENSE).

## Documentation

Full documentation site: **https://nirholas.github.io/bitrefill-plugin/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/bitrefill-plugin&type=Date)](https://www.star-history.com/#nirholas/bitrefill-plugin&Date)

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
