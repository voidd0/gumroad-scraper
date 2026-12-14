# Gumroad Scraper: export to CSV or JSON with Python, Node.js or curl

Gumroad scraper for digital products on Discover: name, price and currency, pay what you want, type, rating and count, rank and link. Search by keyword, category or tag with sort, price, rating and file filters, or read product pages for description, files, versions and refund policy.

This repository has ready scripts for the [Gumroad Scraper: Digital Products, Prices and Ratings](https://apify.com/v0iddo/gumroad-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/gumroad-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "searchQueries": [
    "notion template"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `searchQueries` | array | Words such as notion template, lightroom presets or procreate brushes. |
| `categories` | array | Optional Discover categories, as the path of a category link (design, 3d/3d-modeling, software-development) or by name (Drawing & Painting). |
| `tags` | array | Optional Discover tags such as notion or productivity: products with any of them. |
| `sortBy` | string | Optional. Empty: featured, Gumroad's own order (its top sellers first). |
| `minPrice` | integer | Optional, in the product's own currency (most are USD). |
| `maxPrice` | integer | Optional, in the product's own currency. |
| `zeroPriceOnly` | boolean | Only products listed at 0: pay what you want from 0, or no charge at all. |
| `payWhatYouWantOnly` | boolean | Only products whose buyers choose the price. |
| `minRating` | integer | Optional, 1 to 5 stars. Products without ratings are left out while this is set. |
| `minReviews` | integer | Optional. Only products with at least this many ratings. |
| `fileTypes` | array | Optional formats a product must contain, such as pdf, zip, mp4, psd or epub (Gumroad's own filter). |
| `productTypes` | array | Optional. Only these kinds of product; checked on each row. |
| `includeDetails` | boolean | Off: rows hold what Discover lists show, quick. |
| `productUrls` | array | Gumroad product links such as https://gumroad.com/l/hpqcg or a creator's /l/ link. |
| `searchUrls` | array | Gumroad Discover pages copied from your browser, such as https://gumroad.com/discover?query=notion%20template&sort=best_sellers or https://gumroad.com/3d . |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input, or with the same State key, already returned, so a scheduled run gives each new row once, with isNew true... |
| `stateKey` | string | Optional, with Only new results: a name for the list of rows already returned. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "productId": "rS7gSD0HH4dRnYrlzIQHkg==",
  "permalink": "hpqcg",
  "name": "Headquarters Notion Productivity Template",
  "price": 79,
  "currency": "AUD",
  "isPayWhatYouWant": false,
  "suggestedPrice": null,
  "productType": "digital",
  "recurrence": null,
  "durationInMonths": null,
  "ratingAverage": 5,
  "ratingCount": 203,
  "thumbnailUrl": "https://public-files.gumroad.com/amydmj889wi1brzz5eeztpayq9ii",
  "isSalesLimited": false,
  "quantityRemaining": null,
  "url": "https://gumroad.com/l/hpqcg",
  "position": 1,
  "searchQuery": "notion template",
  "searchCategory": null,
  "searchTags": null,
  "sortBy": "featured",
  "searchResultsTotal": 19799,
  "summary": null,
  "description": null,
  "attributes": null,
  "ratingPercentByStars": null,
  "salesCount": null,
  "coverImages": null,
  "fileFormats": null,
  "fileCount": null,
  "fileSizeBytes": null,
  "versions": null,
  "recurrencePrices": null,
  "refundPolicy": null,
  "isPhysical": null,
  "isPreorder": null,
  "isTieredMembership": null,
  "detailsRead": false,
  "scrapedAt": "2026-12-14T02:43:06Z",
  "isNew": null,
  "firstSeenAt": null
}
```

Fields: `productId`, `permalink`, `name`, `price`, `currency`, `isPayWhatYouWant`, `suggestedPrice`, `productType`, `recurrence`, `durationInMonths`, `ratingAverage`, `ratingCount`, `thumbnailUrl`, `isSalesLimited`, `quantityRemaining`, `url`, `position`, `searchQuery`, `searchCategory`, `searchTags`, `sortBy`, `searchResultsTotal`, `summary`, `description`, `attributes`, `ratingPercentByStars`, `salesCount`, `coverImages`, `fileFormats`, `fileCount`, `fileSizeBytes`, `versions`, `recurrencePrices`, `refundPolicy`, `isPhysical`, `isPreorder`, `isTieredMembership`, `detailsRead`, `scrapedAt`, `isNew`, `firstSeenAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/gumroad-scraper').call({"searchQueries": ["notion template"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~gumroad-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"searchQueries": ["notion template"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$3.82 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
