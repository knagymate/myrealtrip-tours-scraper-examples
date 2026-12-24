# MyRealTrip Tours Scraper: Python & JavaScript examples

Download tours, attraction tickets and activities on MyRealTrip (마이리얼트립) for any destination or keyword as JSON, CSV or Excel, with prices, ratings and booking badges.

MyRealTrip is a South Korean travel platform where Korean travelers book guided tours, attraction tickets and passes.

These examples use the [MyRealTrip Tours & Tickets Scraper](https://apify.com/knagymate/my-real-trip-tours-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by MyRealTrip.

## What you get

- **Price per person** in Korean won and the discount shown next to it (`price`, `discountPercent`)
- **Average rating**, number of reviews and number of wishlist saves (`rating`, `reviewCount`, `wishlistCount`)
- **Badges** for instant confirmation, free cancellation and lowest price guarantee (`instantConfirmation`, `freeCancellation`, `lowestPriceGuarantee`)
- **Details** such as duration, guide language and transport (`attributes`)
- **City** in English and Korean, country and country code (`city`, `cityKorean`, `country`, `countryCode`)
- **Place in the search results**, ads not counted (`position`)
- **Filters** for dates, category, price, rating, guide language and more (`dateFrom`, `category`, `maxPrice`, `minRating`, `guideLanguages`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Tour operators:** compare your prices with similar products sold to Korean travelers
- **Travel agencies:** see which tours and tickets sell best in a destination
- **Market researchers:** count products, prices and ratings by city and category
- **Travel editors:** find well-rated tours for a city guide

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "도쿄",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/my-real-trip-tours-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("price"), item.get("rating"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "도쿄",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/my-real-trip-tours-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.price, item.rating);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 activities or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| See the best-selling tours in Osaka | The tours category for Osaka in the best-selling order of the site. Many of these trips go to Kyoto, Nara or Kobe. | [best-selling-tours.json](examples/best-selling-tours.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |
| Find the cheapest attraction tickets in Bangkok | Tickets and admission only, lowest price per person first. | [cheapest-tickets.json](examples/cheapest-tickets.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |
| Find free-cancellation tours for your dates | Tours in Paris available between 8 and 14 March 2027 that have the free cancellation badge. | [tours-for-dates.json](examples/tours-for-dates.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |
| Compare private tours with pickup | Private tours in Da Nang with pickup, rated 4 or higher, best rating first. | [private-day-tours.json](examples/private-day-tours.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |
| Watch for new products in Jeju | The newest products first. Run it on a schedule and compare `activityId` with the last run. | [new-activities.json](examples/new-activities.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |
| Follow prices for one keyword | Mount Fuji tours for up to 100,000 won per person. Run it daily to follow `price` and `discountPercent`. | [keyword-price-range.json](examples/keyword-price-range.json) | [Run it](https://apify.com/knagymate/my-real-trip-tours-scraper) |

## Integrations

- **Make, Zapier and n8n**: add new prices to Google Sheets, or get a Slack message about a high `discountPercent`.
- **Apify API**: start searches from your own app and load the results into your database.
- **AI agents**: let an assistant look up Korean tour prices through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What can I search for?** A city, a country or a keyword in `search`, or a MyRealTrip search page URL in `searchUrl`. The URL must come from the tours and tickets tab and contain `tab=tour`. Links to a single product page don't work. Korean names match best, but English city names such as Paris work too.

**What are the limits?** One search per run. The Actor returns 100 activities by default; `maxItems` changes that. A date range can be up to 28 days long. A search can return fewer results if fewer products match.

**Which price do I get?** The price per person that the search results show, always in Korean won. It can be a starting price: some private tours are listed from about 2,000 won, so check the product page. The site filters and sorts by the price before the discount, so a discounted product can cost less than your `minPrice`.

**What is not included?** Product descriptions, review texts and free time slots. Names, categories and tags are in Korean, as on the site. When the search matches no city, as with a keyword or a country, `attributes` has fewer details, sometimes none, and never the guide languages.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of MyRealTrip and with the privacy laws that apply to you, for example because a product title can contain the name of a guide.

## Related Actors by the same author

- [MyRealTrip Hotel Scraper](https://apify.com/knagymate/my-real-trip-hotels-scraper): stays on the same site, with prices and availability.
- [Klook Activities Scraper](https://apify.com/knagymate/klook-activities-scraper): tours, tickets and prices on Klook.
- [WAUG Reviews Scraper](https://apify.com/knagymate/waug-reviews-scraper): reviews of tours and attractions on WAUG.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/my-real-trip-tours-scraper/issues). The [Store page](https://apify.com/knagymate/my-real-trip-tours-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
