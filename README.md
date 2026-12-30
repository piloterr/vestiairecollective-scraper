<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vestiairecollective-scraper"><img src="images/banner.png" alt="Vestiaire Collective Scraper API by Piloterr – scrape Vestiaire Collective data as JSON" width="100%"></a>
</p>

# Vestiaire Collective Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Vestiaire Collective Scraper API** lets you extract public data from Vestiaire Collective as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Vestiaire Collective Product API** — Read one Vestiaire Collective listing by product URL: price, brand, size, condition, colour, pictures and seller data.
- **Vestiaire Collective Search API** — Search Vestiaire Collective by keyword or catalog URL: brand, name, price, size, shipping country and link of each resale listing.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Vestiaire Collective Product API](#vestiaire-collective-product-api) | `/v2/vestiairecollective/product` | 200 | Read one Vestiaire Collective listing by product URL |
| [Vestiaire Collective Search API](#vestiaire-collective-search-api) | `/v2/vestiairecollective/search` | 200 | Search Vestiaire Collective by keyword or catalog URL |

## Table of contents

- [How it works](#how-it-works)
- [Vestiaire Collective Product API](#vestiaire-collective-product-api)
- [Vestiaire Collective Search API](#vestiaire-collective-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Vestiaire Collective Product API

Read one Vestiaire Collective listing by product URL: price, brand, size, condition, colour, pictures and seller data.

`GET | POST https://api.piloterr.com/v2/vestiairecollective/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A vestiairecollective.com product URL ending in the item id and .shtml. A keyword or a search URL returns 400. |
| `return_page_source` | boolean | — | Default false. true replaces the listing with result, the rendered HTML. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vestiairecollective/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.vestiairecollective.com/vetements-femme/vestes/chanel/vesteblouson-chanel-la-petite-veste-noire-en-tweed-rose-73024488.shtml",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VestiaireCollectiveProduct = {
  id?: string;
  url?: string;
  name?: string;
  size?: string;
  sold?: boolean;
  brand?: string;
  color?: string;
  image?: string;
  model?: string;
  price?: number;
  images?: string[];
  category?: string;
  currency?: string;
  material?: string;
  universe?: string;
  available?: boolean;
  brand_url?: string;
  condition?: string;
  listed_at?: string;
  like_count?: number;
  negotiable?: boolean;
  ships_from?: string;
  description?: string;
  subcategory?: string;
  seller_badge?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.vestiairecollective.com/vetements-femme/vestes/chanel/vesteblouson-chanel-la-petite-veste-noire-en-tweed-rose-73024488.shtml",
});

const response = await fetch(`https://api.piloterr.com/v2/vestiairecollective/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VestiaireCollectiveProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vestiairecollective/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.vestiairecollective.com/vetements-femme/vestes/chanel/vesteblouson-chanel-la-petite-veste-noire-en-tweed-rose-73024488.shtml"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "73024488",
  "url": "https://www.vestiairecollective.com/women-clothing/jackets/chanel/pink-tweed-la-petite-veste-noire-chanel-jacket-73024488.shtml",
  "name": "La Petite Veste Noire tweed jacket",
  "size": "34 FR",
  "sold": true,
  "brand": "Chanel",
  "color": "Pink",
  "image": "https://images.vestiairecollective.com/images/resized/w=1024,q=75,f=auto,/produit/73024488-1_2.jpg",
  "model": "La Petite Veste Noire",
  "price": 1315,
  "images": [
    "https://images.vestiairecollective.com/images/resized/w=1024,q=75,f=auto,/produit/73024488-1_2.jpg",
    "https://images.vestiairecollective.com/images/resized/w=1024,q=75,f=auto,/produit/73024488-2_2.jpg"
  ],
  "category": "Jackets",
  "currency": "EUR",
  "material": "Tweed",
  "universe": "Women",
  "available": true,
  "brand_url": "https://www.vestiairecollective.com/chanel/",
  "condition": "Very good condition",
  "listed_at": "2026-10-30T12:00:51Z",
  "like_count": 25,
  "negotiable": false,
  "ships_from": "France",
  "description": "Women's Chanel La Petite Veste Noire jacket in pink tweed. Very good condition. Size 34 FR.",
  "subcategory": "Jackets",
  "seller_badge": "Expert"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Listing identifier. |
| `url` | string | Listing URL. |
| `name` | string | Listing title. |
| `size` | string | Size and size standard, when the item has one. |
| `sold` | boolean | Whether the item is sold. |
| `brand` | string | Brand. |
| `color` | string | Colour. |
| `image` | string | Main picture URL. |
| `model` | string | Model line, when given. |
| `price` | integer | Price as a number. |
| `images` | string[] | All picture URLs. |
| `category` | string | Category. |
| `currency` | string | Currency code. |
| `material` | string | Material. |
| `universe` | string | Department, for example Women. |
| `available` | boolean | Availability flag given by the site. |
| `brand_url` | string | Brand page URL. |
| `condition` | string | Condition. |
| `listed_at` | string | Publication date (ISO 8601). |
| `like_count` | integer | Number of likes. |
| `negotiable` | boolean | Whether offers are accepted. |
| `ships_from` | string | Country the parcel leaves from. |
| `description` | string | Listing description. |
| `subcategory` | string | Subcategory. |
| `seller_badge` | string | Seller badge. |

## Vestiaire Collective Search API

Search Vestiaire Collective by keyword or catalog URL: brand, name, price, size, shipping country and link of each resale listing.

`GET | POST https://api.piloterr.com/v2/vestiairecollective/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a search or category URL on vestiairecollective.com. A keyword searches www.vestiairecollective.com; a URL keeps its host. |
| `page` | number | — | Page number, starting at 1. Without it, the page written in the URL is read, else page 1. |
| `return_page_source` | boolean | — | Return the rendered HTML in result instead of the parsed cards. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vestiairecollective/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "chanel",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VestiaireCollectiveSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    size?: string;
    brand?: string;
    image?: string;
    price?: number;
    currency?: string;
    ships_from?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "chanel",
});

const response = await fetch(`https://api.piloterr.com/v2/vestiairecollective/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VestiaireCollectiveSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vestiairecollective/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "chanel"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "73024488",
      "url": "https://www.vestiairecollective.com/vetements-femme/vestes/chanel/vesteblouson-chanel-la-petite-veste-noire-en-tweed-rose-73024488.shtml",
      "name": "Blouson en tweed La Petite Veste Noire",
      "size": "34 FR",
      "brand": "CHANEL",
      "image": "https://images.vestiairecollective.com/images/resized/w=768,q=75,f=auto,/produit/vesteblouson-chanel-la-petite-veste-noire-en-tweed-rose-…",
      "price": 1315,
      "currency": "EUR",
      "ships_from": "France",
      "price_display": "1315 €"
    }
  ],
  "pagination": {
    "next": "https://www.vestiairecollective.com/search/p-2/?q=chanel",
    "page": 1,
    "per_page": 15,
    "total_pages": null,
    "total_results": 999
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listing cards: id, brand, name, url, image, price, price_display, original_price, original_price_display, currency, size, ships_from and tags. Fields a card doe |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].size` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].currency` | string |  |
| `results[].ships_from` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages (null when the count is capped) and next (URL of the following page or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Vestiaire Collective plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Vestiaire Collective?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/vestiairecollective/product` **200**, `/v2/vestiairecollective/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper) for plans.

### What data does the Vestiaire Collective API return?

Each endpoint returns structured JSON: **Vestiaire Collective Product** — `id`, `url`, `name`, `size`, `sold`, `brand`; **Vestiaire Collective Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].size`, `results[].brand`.

### How do I paginate Vestiaire Collective results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=vestiairecollective-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vestiairecollective-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vestiairecollective-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Vestiaire Collective is a trademark of its respective owner. This repository is not affiliated with or endorsed by Vestiaire Collective. Examples are released under the MIT license.</sub>
