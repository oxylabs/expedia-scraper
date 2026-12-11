# Expedia Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Expedia Scraper](https://oxylabs.io/products/web-api/scrape/targets/expedia?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) is a dedicated endpoint for collecting public Expedia data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877); this guide explains how the Expedia Scraper works and provides code examples you can run.

Follow this guide to scrape Expedia using [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877). 

- [What is the Expedia Scraper?](#what-is-the-expedia-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Expedia Scraper?

Expedia sells hotels, flights, cars and packages, and its pages are built around a dated search
rather than a static catalogue. The same hotel has no single price: it has a price for a set of
dates, a party size, a currency and a point of sale, and changing any of those changes the number.

Expedia also runs localised sites per market, each with its own inventory and currency, so the
domain you request is part of the query. Results are rendered client-side, which is why the
example below asks for a rendered page instead of raw HTML. Package pricing is deliberately
bundled, so a flight-plus-hotel total will not equal the two sold separately.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) instead.

## How it works

You can get Expedia results by providing URLs to our service. The API returns an HTML of any Expedia page you request.

### Python code example

The following example shows how to get the result of an Expedia page in HTML format.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
   'source': 'universal',
   'url': 'https://www.expedia.de/Hotel-Search?adults=2&d1=2025-07-04&d2=2025-07-06&destination=Frankfurt%2C%20Deutschland%20%28FRA-Frankfurt%20Intl.%29&endDate=2025-07-06&flexibility=7_DAY&latLong=50.050978%2C8.571705&regionId=4280902&rooms=1&semdtl=&sort=RECOMMENDED&startDate=2025-07-04&theme=&useRewards=false&userIntent=',
   'geo_location': 'Germany'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('YOUR_USERNAME', 'YOUR_PASSWORD'), #Your credentials go here
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with results.
pprint(response.json())
```

Code samples for other programming languages are [here](https://github.com/oxylabs/expedia-scraper/tree/main/code%20samples), and Oxylabs documentation can be found [here](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877).

### Output example

```json
{
  "results": [
    {
      "content": "<!doctype html>\n<html lang=\"en\">\n<head>...</script></body>\n</html>\n",
      "created_at": "2023-06-28 07:52:07",
      "updated_at": "2023-06-28 07:52:11",
      "page": 1,
      "url": "https://www.expedia.de/Hotel-Search?adults=2&d1=2025-07-04&d2=2025-07-06&destination=Frankfurt%2C%20Deutschland%20%28FRA-Frankfurt%20Intl.%29&endDate=2025-07-06&flexibility=7_DAY&latLong=50.050978%2C8.571705&regionId=4280902&rooms=1&semdtl=&sort=RECOMMENDED&startDate=2025-07-04&theme=&useRewards=false&userIntent=",
      "job_id": "7079728156646597633",
      "status_code": 200
    }
  ]
}
```

With Oxylabs' Expedia Scraper, you can entrust us with infrastructure management and web unblocking, allowing you to concentrate on the pivotal aspects – data and its analysis.

If you have questions, please contact us at support@oxylabs.io or via live chat on our website.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Rate and fare monitoring | Hotel rates or flight prices for a property or route across a booking window |
| Market benchmarking | A property against the local set that appears for the same destination and dates |
| Package analysis | What a bundled flight-and-hotel saves against the components priced on their own |
| Destination research | Which properties, carriers and routes surface for a market across the season |
| Localised site comparison | The same stay priced on Expedia's per-market domains, each with its own inventory and currency |
| Review and rating signals | Guest scores and review counts alongside the price, so rank can be read against reputation |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Expedia sites can I collect?

Expedia runs a localised site per market, each with its own currency, language and inventory. Request the domain for the market you want and geo-target to match, or the currency and availability may not be the ones you expect.

### Do I need to send dates and party size?

Yes, for price data. Expedia quotes against a specific stay or itinerary, so a URL without dates and occupancy returns a default view rather than a bookable price.

### Does it render JavaScript?

Yes. Search results and prices load client-side, so request a rendered page. The example below does this through the Universal source.

### Why doesn't a package price match the flight plus the hotel?

Package rates are bundled and discounted separately from the components, so the two will not reconcile. If you need both, collect them as separate queries.

### Is scraping Expedia legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Expedia Scraper API](https://oxylabs.io/products/web-api/scrape/targets/expedia?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) — other travel and web targets
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=expedia-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
