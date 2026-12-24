# Output fields of the MyRealTrip Tours & Tickets Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `activityId` | integer | Product ID on MyRealTrip | `3887547` |
| `name` | string | Product title, in Korean | `도쿄 후지산 핵심코스 1일 버스투어 (한국어 가이드,센겐공원,가와구치호,오시노 핫카이)` |
| `url` | string | Link to the product page | `https://experiences.myrealtrip.com/products/3887547` |
| `category` | string | Category name in Korean | `투어` |
| `categoryCode` | string | Category code in English | `tours` |
| `position` | integer | Place in the search results, ads not counted | `1` |
| `image` | string | Main photo | `https://dry7pvlp22cox.cloudfront.net/mrt-images-prod/2024/11…` |
| `images` | array | All photo links on the search card | `https://dry7pvlp22cox.cloudfront.net/mrt-images-prod/2024/11…` |
| `city` | string | City in English | `Tokyo` |
| `cityKorean` | string | City in Korean | `도쿄` |
| `country` | string | Country in English | `Japan` |
| `countryCode` | string | ISO country code | `JP` |
| `rating` | number | Average rating up to 5, empty without reviews | `4.9` |
| `reviewCount` | integer | Number of reviews | `4196` |
| `wishlistCount` | integer | Number of wishlist saves | `12659` |
| `isTopSeller` | boolean | The seller has the top-rated badge | `true` |
| `price` | number | Price per person shown in the search results | `45947` |
| `discountPercent` | number | Discount in percent, empty if none is shown | `3` |
| `priceCurrency` | string | Always KRW | `KRW` |
| `instantConfirmation` | boolean | Badge: the booking is confirmed at once | `true` |
| `freeCancellation` | boolean | Badge: free cancellation | `false` |
| `lowestPriceGuarantee` | boolean | Badge: lowest price guarantee | `false` |
| `tags` | array | All badges on the search card, in Korean | `즉시 확정` |
| `attributes` | array | Details such as duration, guide language and transport, in Korean. Can be empty for keyword searches | `버스/택시투어` |
| `search` | string | Search text used | `도쿄` |
| `dateFrom` | string | First day of the date filter, empty without dates | `2027-03-08` |
| `dateTo` | string | Last day of the date filter, empty without dates | `2027-03-14` |
| `scrapedAt` | string | Time of scraping in UTC | `2026-12-23T22:54:59Z` |
