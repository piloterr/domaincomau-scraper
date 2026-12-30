<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=domaincomau-scraper"><img src="images/banner.png" alt="Domain.com.au Scraper API by Piloterr – scrape Domain.com.au data as JSON" width="100%"></a>
</p>

# Domain.com.au Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Domain.com.au Scraper API** lets you extract public data from Domain.com.au as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Domain.com.au Property API** — Read one Domain.com.au listing from its URL: price, features, address, coordinates, photos, agency, agents and inspection times.
- **Domain.com.au Search API** — Search Domain.com.au listings for sale, rent or sold by suburb or search URL, with price, features, address, agency and paging.

Use it for property price monitoring, market analytics, investment sourcing or rental yield models.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Domain.com.au Property API](#domaincomau-property-api) | `/v2/domaincomau/property` | 200 | Read one Domain.com.au listing from its URL |
| [Domain.com.au Search API](#domaincomau-search-api) | `/v2/domaincomau/search` | 200 | Search Domain.com.au listings for sale, rent or sold by suburb or search URL, with price, features, address, agency and paging. |

## Table of contents

- [How it works](#how-it-works)
- [Domain.com.au Property API](#domaincomau-property-api)
- [Domain.com.au Search API](#domaincomau-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Domain.com.au Property API

Read one Domain.com.au listing from its URL: price, features, address, coordinates, photos, agency, agents and inspection times.

`GET | POST https://api.piloterr.com/v2/domaincomau/property` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Domain listing URL. The path ends with the listing id. |
| `return_page_source` | boolean | — | Optional. Default false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/domaincomau/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.domain.com.au/7d-27-31-ocean-street-n-bondi-nsw-2026-2021178032",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DomainComAuProperty = {
  id?: number;
  url?: string;
  image?: string;
  price?: number;
  state?: string;
  agents?: {
    name?: string;
    email?: string;
    phone?: string;
    photo?: string;
    profile_url?: string;
  }[];
  images?: string[];
  status?: string;
  street?: string;
  suburb?: string;
  address?: string;
  bedrooms?: number;
  currency?: string;
  headline?: string;
  latitude?: number;
  postcode?: string;
  agency_id?: number;
  bathrooms?: number;
  carspaces?: number;
  listed_at?: string;
  longitude?: number;
  price_max?: number;
  agency_url?: string;
  auction_at?: unknown;
  promo_type?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.domain.com.au/7d-27-31-ocean-street-n-bondi-nsw-2026-2021178032",
});

const response = await fetch(`https://api.piloterr.com/v2/domaincomau/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DomainComAuProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/domaincomau/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.domain.com.au/7d-27-31-ocean-street-n-bondi-nsw-2026-2021178032"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": 2021178032,
  "url": "https://www.domain.com.au/7d-27-31-ocean-street-n-bondi-nsw-2026-2021178032",
  "image": "https://rimh2.domainstatic.com.au/Oq0vqQyOB632hw2pt9TRSB5RRag=/fit-in/1920x1080/filters:format(webp):quality(85):no_upscale()/2021178032_…",
  "price": 1750000,
  "state": "NSW",
  "agents": [
    {
      "name": "example",
      "email": "example",
      "phone": "example",
      "photo": "example",
      "profile_url": "example"
    },
    {
      "name": "example",
      "email": "example",
      "phone": "example",
      "photo": "example",
      "profile_url": "example"
    }
  ],
  "images": [
    "https://rimh2.domainstatic.com.au/Oq0vqQyOB632hw2pt9TRSB5RRag=/fit-in/1920x1080/filters:format(webp):quality(85):no_upscale()/2021178032_…",
    "https://rimh2.domainstatic.com.au/YC4YQ75EMRylMceVgtaGBVGHTeE=/fit-in/1920x1080/filters:format(webp):quality(85):no_upscale()/2021178032_…"
  ],
  "status": "live",
  "street": "Ocean Street N",
  "suburb": "Bondi",
  "address": "7D/27-31 Ocean Street N, Bondi NSW 2026",
  "bedrooms": 2,
  "currency": "AUD",
  "headline": "Elevated Apartment In The North East Corner With Ocean And Harbour Views",
  "latitude": -33.8918989,
  "postcode": "2026",
  "agency_id": 425,
  "bathrooms": 1,
  "carspaces": 1,
  "listed_at": "2026-09-23T11:29:00+10:00",
  "longitude": 151.2623893,
  "price_max": null,
  "agency_url": "https://www.domain.com.au/real-estate-agencies/raywhitedoublebay-425/",
  "auction_at": null,
  "promo_type": "premium_plus"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | integer | Domain listing id. |
| `url` | string | Listing URL. |
| `image` | string | First photo URL. |
| `price` | integer | Price, or lower bound of a range. |
| `state` | string | Australian state code. |
| `agents[]` | object[] | Listing agents: name, phone, email, profile_url and photo. |
| `agents[].name` | string |  |
| `agents[].email` | string |  |
| `agents[].phone` | string |  |
| `agents[].photo` | string |  |
| `agents[].profile_url` | string |  |
| `images` | string[] | Photo URLs. |
| `status` | string | Listing status reported by the site, such as live. |
| `street` | string | Street name. |
| `suburb` | string | Suburb. |
| `address` | string | Full address. |
| `bedrooms` | integer | Number of bedrooms. |
| `currency` | string | AUD when a price is present. |
| `headline` | string | Headline of the advert. |
| `latitude` | number | Latitude of the property. |
| `postcode` | string | Postcode. |
| `agency_id` | integer | Domain agency id. |
| `bathrooms` | integer | Number of bathrooms. |
| `carspaces` | integer | Number of car spaces. |
| `listed_at` | string | Listing date. |

## Domain.com.au Search API

Search Domain.com.au listings for sale, rent or sold by suburb or search URL, with price, features, address, agency and paging.

`GET | POST https://api.piloterr.com/v2/domaincomau/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Suburb with state and postcode, a location slug, or a Domain search URL. |
| `mode` | string | — | sale, rent, or sold when query is a place. |
| `page` | number | — | Page from 1. |
| `return_page_source` | boolean | — | Optional. Default false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/domaincomau/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "Bondi NSW 2026",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type DomainComAuSearch = {
  results?: {
    id?: number;
    tag?: unknown;
    url?: string;
    image?: string;
    price?: number;
    state?: string;
    title?: string;
    agents?: string[];
    suburb?: string;
    address?: string;
    bedrooms?: number;
    currency?: string;
    latitude?: number;
    postcode?: string;
    bathrooms?: number;
    carspaces?: number;
    longitude?: number;
    price_max?: unknown;
    auction_at?: unknown;
    promo_type?: string;
    agency_name?: string;
    listing_type?: string;
    price_period?: unknown;
    land_area_sqm?: unknown;
    price_display?: string;
    [key: string]: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "Bondi NSW 2026",
});

const response = await fetch(`https://api.piloterr.com/v2/domaincomau/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as DomainComAuSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/domaincomau/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "Bondi NSW 2026"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": 2021178032,
      "tag": null,
      "url": "https://www.domain.com.au/7d-27-31-ocean-street-n-bondi-nsw-2026-2021178032",
      "image": "https://rimh2.domainstatic.com.au/KAIUr4MxPgKd34aNY5ZXvaragds=/720x540/filters:format(webp):quality(85)/2021178032_1_1_260923_012858-w413…",
      "price": 1750000,
      "state": "NSW",
      "title": "7D/27-31 Ocean Street N, Bondi NSW 2026",
      "agents": [
        "example",
        "example"
      ],
      "suburb": "Bondi",
      "address": "7D/27-31 Ocean Street N, Bondi NSW 2026",
      "bedrooms": 2,
      "currency": "AUD",
      "latitude": -33.8919,
      "postcode": "2026",
      "bathrooms": 1,
      "carspaces": 1,
      "longitude": 151.26239,
      "price_max": null,
      "auction_at": null,
      "promo_type": "premium_plus",
      "agency_name": "Ray White Double Bay",
      "listing_type": "listing",
      "price_period": null,
      "land_area_sqm": null,
      "price_display": "$1,750,000"
    }
  ],
  "pagination": {
    "next": "https://www.domain.com.au/sale/bondi-nsw-2026/?page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 17,
    "total_results": 351
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listing cards of the requested page: id, url, title, price fields, features, address, agency and inspection times. |
| `results[].id` | integer |  |
| `results[].tag` | null |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].state` | string |  |
| `results[].title` | string |  |
| `results[].agents` | string[] |  |
| `results[].suburb` | string |  |
| `results[].address` | string |  |
| `results[].bedrooms` | integer |  |
| `results[].currency` | string |  |
| `results[].latitude` | number |  |
| `results[].postcode` | string |  |
| `results[].bathrooms` | integer |  |
| `results[].carspaces` | integer |  |
| `results[].longitude` | number |  |
| `results[].price_max` | null |  |
| `results[].auction_at` | null |  |
| `results[].promo_type` | string |  |
| `results[].agency_name` | string |  |
| `results[].listing_type` | string |  |
| `results[].price_period` | null |  |
| `results[].land_area_sqm` | null |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Property | Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track asking prices and price drops per area.
- **Market analytics** — Measure inventory, days on market and price per m² / sqft.
- **Investment sourcing** — Detect undervalued properties as soon as they are listed.
- **Rental yield models** — Combine sale and rent listings to estimate yields.
- **Proptech products** — Power portals, valuation tools and alerts with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Domain.com.au plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Domain.com.au?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/domaincomau/property` **200**, `/v2/domaincomau/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper) for plans.

### What data does the Domain.com.au API return?

Each endpoint returns structured JSON: **Domain.com.au Property** — `id`, `url`, `image`, `price`, `state`, `agents[]`; **Domain.com.au Search** — `results[]`, `results[].id`, `results[].tag`, `results[].url`, `results[].image`, `results[].price`.

### How do I paginate Domain.com.au results?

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

- [Apartments Scraper API](https://github.com/piloterr/apartments-scraper)
- [Argenprop Scraper API](https://github.com/piloterr/argenprop-scraper)
- [Centris Scraper API](https://github.com/piloterr/centris-scraper)
- [Daft Scraper API](https://github.com/piloterr/daft-scraper)
- [Fotocasa Scraper API](https://github.com/piloterr/fotocasa-scraper)
- [Funda Scraper API](https://github.com/piloterr/funda-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=domaincomau-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=domaincomau-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=domaincomau-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Domain.com.au is a trademark of its respective owner. This repository is not affiliated with or endorsed by Domain.com.au. Examples are released under the MIT license.</sub>
