# Carrefour MAF Scraper

Extract structured data from [carrefouruae.com](https://carrefouruae.com) — Carrefour MAF domains such as carrefouruae.com across UAE, Saudi Arabia, Egypt, Qatar, Pakistan, Lebanon and Kenya. Outputs English or Arabic product text, product price, availability, image URL, product URL, basket totals, incremental change status, notifications and structured JSON records.

**[Carrefour MAF Scraper on Apify →](https://apify.com/blackfalcondata/carrefour-maf-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 market, ↕️ sort by, 📝 description format, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 50.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from carrefouruae.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from carrefouruae.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "market": "mafuae",
  "query": "milk",
  "maxResults": 5,
  "includeDetails": false
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `productIds` | array | `[]` | Track a specific shopping list by GTIN/barcode or Carrefour product ID. Product URLs are also accepted here. Pair with quantities to compute per-line basket totals. |
| `productUrls` | array | `[]` | Carrefour MAF product URLs to scrape directly, e.g. https://www.carrefouruae.com/mafuae/en/p/1872989. |
| `categoryUrls` | array | `[]` | Carrefour MAF category or search URLs. Pasted URLs are fetched as-is and paginated with currentPage, so site filters/sort parameters are preserved. |
| `startUrls` | array | `[]` | Paste Carrefour MAF product, search or category URLs. Product URLs are scraped directly; search/category URLs are fetched as pasted and paginated, including URL filters and sort parameters. |
| `query` | string | `""` | Product search keywords. Use a single term like "milk" or paste a JSON array such as ["milk","rice"]. Ignored when productIds/productUrls are supplied. |
| `market` | enum | `"mafuae"` | Carrefour MAF market to scrape. Start URLs override this when the URL contains a market path such as /mafqat/en/. |
| `categories` | array | `[]` | Local category filter after fetch. Use terms such as "Dairy", "Electronics", "Fresh Food" or "Baby". |
| `rayonIds` | array | `[]` | Advanced MAF category IDs used as category routes, e.g. F21600000 for Dairy & Eggs on UAE. |
| `quantities` | object,string | `{}` | Optional per-product quantities. Accepts an object map like {"1872989": 2} or array pairs like [{"productId":"1872989","qty":2}]. |
| `maxResults` | integer | `50` | Maximum number of product rows to push. Use 0 only when you intentionally want all products for the selected query/category. |
| `maxResultsPerScrape` | integer | — | Compatibility alias for maxResults. If maxResults is not set, this value is used. |
| `usePagination` | boolean | `true` | Whether to fetch additional pages after the first page for query/category runs. |
| `pageSize` | integer | `60` | Products requested per page. |
| `priceMin` | number | — | Only emit products with price greater than or equal to this value. |
| `priceMax` | number | — | Only emit products with price less than or equal to this value. |
| `unitPriceMin` | number | — | Only emit products with per-unit price greater than or equal to this value. |
| `unitPriceMax` | number | — | Only emit products with per-unit price less than or equal to this value. |
| `inStockOnly` | boolean | `false` | Drop products flagged as unavailable. |
| `ingredientFilter` | string | — | Case-insensitive substring filter on detailed ingredient text. Use a single term or JSON array of terms that all must match. |
| `sortBy` | enum | — | Optional ordering before maxResults is applied. |
| `includeDetails` | boolean | `false` | Fetch each product page for extra metadata such as meta description and brand details. Disabled by default because MAF product detail pages are large; enable for smaller runs. |
| `compact` | boolean | `false` | Keep only the core product, price, availability, basket and image fields. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string and empty-array fields from each record before push. |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. |
| `descriptionMaxLength` | integer | `0` | Truncate product description text after this many characters. Use 0 for no truncation. |
| `incrementalMode` | boolean | `false` | Compare against previous runs for the same scope and emit changeType for new, updated, unchanged or expired products. |
| `stateKey` | string | — | Optional stable ID for the tracked search/basket universe. Leave empty to auto-generate from search inputs. |
| `emitUnchanged` | boolean | `false` | Include products with no detected change in incremental output. |
| `emitExpired` | boolean | `false` | Include products that disappeared since the previous run for the same state key. |
| `skipReposts` | boolean | `false` | When incremental mode is enabled, skip products whose content matches a prior expired row. |
| `notifyOnlyChanges` | boolean | `false` | When incremental mode is enabled, only send notifications for changed products. |
| `notificationLimit` | integer | `5` | Maximum number of products included in each notification message. |
| `telegramToken` | string | — | Telegram bot token from @BotFather. |
| `telegramChatId` | string | — | Telegram chat or channel ID. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API access token. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone-number ID. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without +. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings -> API & Integrations to receive your results. Notion is supported today (a run-summary page); other MCP connectors are best-effort as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 86-field schema. Missing values are `null` — never omitted.

- `listingId`
- `productId`
- `gtin`
- `sku`
- `mpn`
- `cdbase`
- `metiRef`
- `facilityId`
- `facilityServiceId`
- `title`
- `name`
- `brand`
- `packaging`
- `entityName`
- `category`
- `categoryName`
- `categoryPath`
- `categoryIds`
- `breadcrumbs`
- `subcategory`
- `location`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `regulatedName`
- `productBenefits`
- `consumerBenefits`
- `ingredients`
- `nutriscore`
- `ecoscore`
- `allergens`
- `nutrition`
- `price`
- `priceText`
- `priceValue`
- `regularPrice`
- `regular_price`
- `priceCurrency`
- `currency`
- `unitPrice`
- `unitPriceUnit`
- `available`
- `in_stock`
- `purchasable`
- `purchaseMin`
- `purchaseMax`
- `quantity`
- `linePrice`
- `lineUnitPrice`
- `basketKey`
- `listingType`
- `publishedAt`
- `publishedAge`
- `validThrough`
- `url`
- `portalUrl`
- `canonical_url`
- `main_image`
- `images`
- `imageUrl`
- `galleryUrls`
- `weight`
- `color`
- `size`
- `material`
- `style`
- `features`
- `attributes`
- `rating_value`
- `review_count`
- `sellerName`
- `sellerType`
- `sellerUrl`
- `sellerWebsite`
- `contactEmail`
- `contactPhone`
- `condition`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `scraped_at`
- `source`
- `contentHash`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "f5886984a57d94d173613dde781b8af6ef3fb718cb4e754a9dbd5fc1f118b8bc",
  "productId": "1872989",
  "gtin": "1872989",
  "sku": "1872989",
  "mpn": null,
  "cdbase": null,
  "metiRef": null,
  "facilityId": "0000",
  "facilityServiceId": "SLOTTED",
  "title": "Savushkin 1% Fat Cottage Cheese 200g",
  "name": "Savushkin 1% Fat Cottage Cheese 200g",
  "brand": "savushkin"
}
```

*Truncated — full records contain 86 fields. See Output fields for the complete schema.*

**[Try Carrefour MAF Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/carrefour-maf-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.01 |
| Result | $0.002 |

See the [actor on Apify](https://apify.com/blackfalcondata/carrefour-maf-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape carrefouruae.com?**
Use this actor on Apify to extract structured data from carrefouruae.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get carrefouruae.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape carrefouruae.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check carrefouruae.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [REMA 1000 Scraper](https://apify.com/blackfalcondata/rema1000-scraper?fpr=1h3gvi) — Danish grocery prices, offers and product data from REMA 1000
- [Netto Scraper](https://apify.com/blackfalcondata/netto-scraper?fpr=1h3gvi) — Danish grocery offers and product data from Netto
- [Lidl Scraper](https://apify.com/blackfalcondata/lidl-scraper?fpr=1h3gvi) — Danish grocery offers and product data from Lidl
- [Nemlig Scraper](https://apify.com/blackfalcondata/nemlig-scraper?fpr=1h3gvi) — Danish online grocery products, prices and availability from nemlig.com
- [SuperBrugsen Scraper](https://apify.com/blackfalcondata/superbrugsen-scraper?fpr=1h3gvi) — Danish grocery products and leaflet offers from SuperBrugsen
- [Coop365 Scraper](https://apify.com/blackfalcondata/coop365-scraper?fpr=1h3gvi) — Danish grocery products and leaflet offers from Coop 365

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Carrefour MAF Scraper](https://apify.com/blackfalcondata/carrefour-maf-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
