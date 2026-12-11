# Shein Scraper API

[![Oxylabs promo code](https://github.com/oxylabs/shein-scraper/blob/main/20-Shein-Scraper-API.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=shein-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=shein-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=shein-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=shein-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Shein Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/shein?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877) is a dedicated endpoint for collecting public Shein product data, reached through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877). It combines **automated proxy management, web data access, and parsing** to collect structured data from any public website at scale.

This brief guide explains how the Shein Scraper works and provides code examples to get started right away.

- [What does a Shein scraper do?](#what-does-a-shein-scraper-do)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What does a Shein scraper do?

A Shein scraper collects publicly available data from Shein pages so you don't gather it by
hand. Give it a URL and it returns product titles, prices, sizes, colours, images and customer ratings as HTML, parsed JSON or Markdown.

Shein serves much of its content through JavaScript and blocks plain HTTP clients that request too
many pages, so a simple script stops working quickly. Oxylabs runs each request through a
residential proxy, renders the page and retries on failure, so you get the page content instead of
a block page. You send a URL for any category, search and product pages; the API returns the result.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877) instead.

### How it works

You can get Shein results by providing your own URLs to our service. We can return the HTML, parsed JSON, or Markdown output for any Shein page you like.

#### Python code example

The example below illustrates how you can get HTML of Shein page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://m.shein.com/eur/kids?lang=en&ref=m&rep=dir&ret=meur'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/shein-scraper/tree/main/code%20examples)

#### Output Example
```json
{
  "results": [
    {
      "content": " \n\n  <!DOCTYPE html>\n<html\n  lang=\"en\"\n  mir=\"ltr\"\n  brd=\"sh\"\n>\n\n<head>\n    <meta name=\"theme-color\" ... </html>",
      "created_at": "2023-12-18 10:36:00",
      "updated_at": "2023-12-18 10:36:02",
      "page": 1,
      "url": "https://m.shein.com/eur/kids?lang=en&ref=m&rep=dir&ret=meur",
      "job_id": "7142462499311336449",
      "status_code": 200
    }
  ]
}
```
With our Shein Scraper, you can seamlessly gather public data from any Shein web page. Retrieve the essential product details like fabric type, size availability, or customer ratings, to study the fashion industry trends and outperform your competitors. If you need any assistance, feel free to reach out to our dedicated support team via live chat or reach us at our email support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Price monitoring | Current prices and discounts on the listings you track |
| Competitor research | What rival sellers list, at what price, and how often it changes |
| Product and market research | Which products appear for a search term, and in what order |
| Catalogue enrichment | Titles, images, descriptions and attributes for your own catalogue |
| Review and rating analysis | Ratings and review volume as signals of demand and quality |
| Trend spotting | New arrivals and category movement over time |

## Why choose Oxylabs?

- **Gets through anti-bot defenses:** Shein pages come back as content instead of a block page.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Reliable success rates:** built to keep working as the target site's markup and anti-bot defenses change.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is it legal to scrape Shein?

Scraping publicly available data is generally allowed, but it depends on your jurisdiction, the data
you collect and how you use it. Respect the site's terms, avoid personal data and get legal advice
for your specific project.

### What output formats can I get?

HTML, parsed JSON or Markdown. Markdown is the most convenient when the result goes into an LLM
prompt or a knowledge base.

### Can I get results for a specific country?

Yes. Set `geo_location` in the payload and the request is made from that country, so prices,
currency and availability match what a local shopper sees.

### Do I have to handle CAPTCHAs, proxies or retries?

No. Proxy rotation, CAPTCHA handling, JavaScript rendering and retries are part of the API. You send
a URL and get the result back.

### How many pages can I request at once?

The API is built for scale and the limit depends on your plan — see
[pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877). Requests run in parallel, and you are charged for
successful results.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877) — all parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877)

Other e-commerce scraping repositories: [Amazon Scraper](https://github.com/oxylabs/amazon-scraper), [eBay Scraper](https://github.com/oxylabs/ebay-scraper), [Etsy Scraper](https://github.com/oxylabs/etsy-scraper), [Shein Scraper](https://github.com/oxylabs/shein-scraper), [Walmart Scraper](https://github.com/oxylabs/walmart-scraper), [AliExpress Scraper](https://github.com/oxylabs/aliexpress-scraper), [Zara Scraper](https://github.com/oxylabs/zara-scraper)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=shein-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
