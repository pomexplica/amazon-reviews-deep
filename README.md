# Amazon Reviews Scraper - Full Text, 22 Sites, AI Summary

Amazon reviews with full text from 22 Amazon sites: rating, title, text, date, country, language, author, verified, helpful votes, variant, photos. Amazon.com.br: up to 1,000 per product with all filters. Free product row with Amazon's AI summary and aspects. By ASIN or URL.

**[Run it on Apify](https://apify.com/pomlabs/amazon-reviews-deep?utm_source=github&utm_medium=readme&utm_campaign=amazon-reviews-deep)**: no install, free credit on a new Apify account.

Get **Amazon customer reviews with the full text** as clean JSON from **22 Amazon sites**: star rating, title, text, date, reviewer country and language, author, verified purchase, Vine, helpful votes, variant, photos and videos. Add the product details and **Amazon's AI "Customers say" summary with every aspect** (how many customers mention it, positive and negative) in a free row.

Since 2025 Amazon shows only a few featured reviews to visitors who are not signed in, and most review scrapers stop there. **On Amazon.com.br (Brazil) this Actor reads the full review list**, with all of Amazon's own filters: stars (or positive/critical), keywords, verified purchases, reviews with media, this variant only and a date range. Other sites return the reviews Amazon shows on the product page.

**You pay only for reviews delivered.** Product rows, summary rows, wrong ASINs, products without reviews and blocked requests are free.

## What you get

For each review:
- `rating` (1 to 5), `title`, `text` (line breaks kept), `position`
- `date` (YYYY-MM-DD), `country` of the reviewer and `language` (Amazon lists reviews from other countries and languages too)
- `author`, `authorProfileUrl`, `authorId`, `authorAvatar` (turn off with `includeReviewerData: false`)
- `verifiedPurchase`, `isAmazonVine`, `helpfulVotes`, `helpfulText`
- `variant` and `variantAttributes` (color, size, model), `variantAsin`
- `images` (full size) and `videos` (stream links)
- `reviewId`, `reviewUrl`, `asin`, `marketplace`, `productTitle`, `filters`, `scrapedAt`

Free rows:
- **Product** (`includeProductDetails`): title, brand, price, seller (name, id and link), categories, image, average rating, total ratings, **star distribution (percent per star)**, **`customersSay`** (Amazon's AI summary) and **`aspects`** (e.g. quality, battery life: sentiment, mentions, positive, negative, the AI sentence and customer quotes).
- **Summary** (`includeSummary`, on by default): average rating and share of 1-2 star reviews of the reviews delivered, **by variant and by month** (spot when quality dropped), verified share, media share, and the product's star distribution.

## Which Amazon sites

| Site | What you get |
|---|---|
| Amazon.com.br (Brazil) | Full review list: up to 100 per filter, every filter below, up to 1000 per product combining star ratings and both sort orders |
| Amazon.com (US) | The 8 reviews Amazon shows, plus the AI summary and aspects |
| UK, Germany, France, Italy, Spain, Canada, Mexico, India, Japan, Australia, Netherlands, Sweden, Poland, Belgium, Singapore, UAE, Saudi Arabia, Turkey, Egypt, Ireland | The 5 to 13 reviews on the product page (local and from other countries), plus the AI summary where Amazon has it |

Filters on the other sites are applied by the Actor to the reviews shown.

## Use cases

- **Product research and sourcing:** what buyers love and hate, with the AI aspects and the negative quotes.
- **Competitor monitoring:** new critical reviews since a date, most recent first.
- **Quality tracking:** the monthly trend in the summary row shows when 1-2 star reviews went up.
- **Sentiment analysis and AI training data:** real reviews in many languages, with rating labels.

## Input

| Field | Type | Description |
|---|---|---|
| `products` | array | ASINs (`B09B8XVSDP`) or product / review page URLs of any Amazon site. The site in a URL wins over `country` |
| `country` | string | `br` (default), `com`, `uk`, `de`, `fr`, `it`, `es`, `ca`, `mx`, `in`, `jp`, `au`, `nl`, `se`, `pl`, `be`, `sg`, `ae`, `sa`, `tr`, `eg`, `ie` |
| `maxReviewsPerProduct` | integer | 1 to 1000. Default `20` |
| `stars` | array | `["1","2"]`, or `["critical"]` (1-3) / `["positive"]` (4-5). Empty = all |
| `sort` | string | `helpful` (default) or `recent` (default when a date filter is set) |
| `keywords` | array | Only reviews mentioning one of these words |
| `reviewLanguages` | array | Only reviews in these languages (`English`, `pt`, `es`...) |
| `reviewsNewerThan` / `reviewsOlderThan` | string | `2026-11-01` or `30 days`, `6 months`, `1 year` |
| `verifiedOnly`, `mediaOnly`, `currentVariantOnly` | boolean | Amazon's filters |
| `includeProductDetails` | boolean | Free product row with the AI summary |
| `addProductDataToReviews` | boolean | Copy rating, distribution and AI summary into each review |
| `includeSummary` | boolean | Free summary row (default on) |
| `includeReviewerData` | boolean | Reviewer name and profile (default on) |
| `deduplicateReviews` | boolean | Same review under several ASINs only once (default on) |

```json
{
  "products": ["B09B8XVSDP", "https://www.amazon.it/dp/B088NRLMPV"],
  "maxReviewsPerProduct": 100,
  "stars": ["critical"],
  "reviewsNewerThan": "90 days",
  "verifiedOnly": true,
  "includeProductDetails": true
}
```

## Output

```json
{
  "reviewId": "R0EXAMPLE00001",
  "position": 1,
  "rating": 5,
  "title": "Música e vida .",
  "text": "Minha alexa maravilhosa também é aqui da amazom ...uso todo dia, recomendo.",
  "date": "2026-11-23",
  "country": "BR",
  "author": "Cliente Exemplo",
  "authorProfileUrl": "https://www.amazon.com.br/gp/profile/amzn1.account.EXAMPLE0000000000000000000",
  "verifiedPurchase": true,
  "isAmazonVine": false,
  "helpfulVotes": 0,
  "variant": "Cor: Preto | Configuração: Echo Dot",
  "variantAsin": "B09B8XVSDP",
  "images": [],
  "videos": [],
  "reviewUrl": "https://www.amazon.com.br/gp/customer-reviews/R0EXAMPLE00001",
  "asin": "B09B8XVSDP",
  "marketplace": "br",
  "productTitle": "Echo Dot Smart speaker com Alexa, som vibrante e potente, Wi-Fi e Bluetooth | Cor Branca, com Acesso Antecipado à Alexa+",
  "scrapedAt": "2026-11-23T18:00:00Z",
  "status": "ok"
}
```

AI aspect in the product row (Amazon.com):

```json
{"aspect": "battery life", "sentiment": "mixed", "mentions": 2110, "positive": 947, "negative": 1163,
 "summary": "Customers have mixed experiences with the phone's battery life, with some reporting 97% and 100% capacity, while others find it not good.",
 "quotes": ["...took It to get checked and was determined to be a bad battery. seller does not provide any assistance..."]}
```

A line that is not charged:

```json
{"input": "B000000000", "status": "not_found", "error": "Product not found on this Amazon site", "asin": "B000000000", "marketplace": "br"}
```

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Review delivered | $0.0015 | $0.0012 | $0.0011 | $0.001 |

Product, summary and error rows are free. No start fee. Set a maximum cost per run, or use `maxReviewsPerProduct`, and the Actor stops cleanly.

## FAQ

**Do I need an Amazon account or cookies?** No. Just paste the ASINs or links.

**Why only a few reviews outside Brazil?** That is what Amazon shows today without signing in; Amazon.com shows 8 even to signed-in accounts. Amazon Brazil still lists the full review history.

**What if Amazon limits the full list?** The Actor then returns the reviews on the product page, marked `"source": "product_page"`, and says so in the run status.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads reviews that Amazon publishes for its customers. You are responsible for how you use the data.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~amazon-reviews-deep/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"products": ["B09B8XVSDP"], "country": "br", "maxReviewsPerProduct": 20}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/amazon-reviews-deep").call(run_input={"products": ["B09B8XVSDP"], "country": "br", "maxReviewsPerProduct": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add amazon-reviews-deep "https://mcp.apify.com?tools=pomlabs/amazon-reviews-deep" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=amazon-reviews-deep)
