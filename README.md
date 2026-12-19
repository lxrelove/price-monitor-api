# Price Monitor API

## What it does

A small Node.js and Express API that watches product pages for you. You register a product URL together with a target price and a CSS selector that points at the price on the page; the API then:

- fetches the page and extracts the current price;
- keeps a price history for every product;
- checks all registered products again every hour;
- can send a Telegram message when the price falls to or below your target.

Prices are parsed from common formats, including European ones such as `1.299,99 €` and US ones such as `$1,299.99`.

## Requirements

- Node.js 18 or newer (a recent LTS version is recommended);
- npm, to install the dependencies;
- an internet connection, so the API can fetch the product pages;
- optionally, a Telegram bot token and chat ID if you want price-drop alerts.

The dependencies in `package.json` are `express`, `axios`, `cheerio` and `dotenv`.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/lxrelove/price-monitor-api.git
   cd price-monitor-api
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Optionally create a `.env` file in the repository folder for the settings:

   ```env
   PORT=3000
   TELEGRAM_BOT_TOKEN=your-telegram-bot-token
   TELEGRAM_CHAT_ID=your-telegram-chat-id
   ```

   `PORT` defaults to `3000`. The Telegram values are optional: without them, alerts are skipped and a warning is logged instead. Never commit real tokens to the repository.

## Running it

1. Start the server:

   ```bash
   npm start
   ```

   This runs `node server.js`. You should see `Price Monitor API running on port 3000`.

2. Check that it is up:

   ```bash
   curl http://localhost:3000/health
   ```

   Expected response: `{"status": "ok", "monitored": 0}`

3. Register a product with one of the examples below. The first price check happens immediately, then all products are re-checked every hour.
4. Stop the server with `Ctrl+C`.

## Usage examples

### Register a product

`selector` is a CSS selector for the element that contains the price on the product page. Use your browser's developer tools (right-click the price, then **Inspect**) to find it.

```bash
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless headphones",
    "url": "https://shop.example.com/headphones",
    "selector": ".price",
    "targetPrice": 79.99
  }'
```

Response (`201`):

```json
{
  "id": 1,
  "name": "Wireless headphones",
  "url": "https://shop.example.com/headphones",
  "selector": ".price",
  "targetPrice": 79.99,
  "currentPrice": 99.99,
  "history": [{"price": 99.99, "checkedAt": "2026-01-01T10:00:00.000Z"}],
  "createdAt": "2026-01-01T10:00:00.000Z"
}
```

`name` and `selector` are optional: the name defaults to the URL host name, and without a selector the API tries a list of common price selectors such as `.price` and `[itemprop="price"]`. `url` and a positive `targetPrice` are required; the URL must start with `http://` or `https://`.

### List products and view one product

```bash
curl http://localhost:3000/api/products
curl http://localhost:3000/api/products/1
```

### Check a product now

```bash
curl -X POST http://localhost:3000/api/products/1/check
```

This fetches the page again, appends the price to the history and sends a Telegram alert if the price is at or below the target.

### Remove a product

```bash
curl -X DELETE http://localhost:3000/api/products/1
```

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Service status and number of monitored products |
| `POST` | `/api/products` | Register a product and check its price immediately |
| `GET` | `/api/products` | List all monitored products |
| `GET` | `/api/products/:id` | Get one product with its price history |
| `POST` | `/api/products/:id/check` | Re-check one product now |
| `DELETE` | `/api/products/:id` | Stop monitoring a product |

## Project structure

```text
price-monitor-api/
|-- server.js       # Express app: scraping, price parsing, scheduler, alerts
|-- package.json    # Dependencies and the npm start script
`-- README.md
```

Inside `server.js`: `parsePrice()` converts price text to a number, `fetchPrice()` downloads a page with axios and reads it with cheerio, `checkProduct()` updates the history and sends alerts, and a `setInterval` timer re-checks every product once an hour.

## Limits

- Everything is stored in memory: restarting the server deletes all registered products and their history. There is no database.
- Scraping depends on the page layout. If a shop changes its markup, the selector stops matching and checks fail with `Price not found` until you register the product again with a new selector.
- Pages that render prices with JavaScript, require a login, or block automated requests cannot be read: the API only downloads the static HTML.
- Only check pages you are allowed to access, and respect each site's terms of use and robots rules. The built-in schedule checks each product at most once an hour.
- Telegram alerts are sent on every check while the price stays at or below the target, including the hourly automatic checks, so you may receive repeated messages.
- There is no authentication or rate limiting: anyone who can reach the API can add and delete products, so do not expose it publicly without adding your own protections.
- Prices are compared as plain numbers with no currency handling: use a target price in the same currency as the product page.
