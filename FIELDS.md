# Input and output fields of the MyRealTrip Tours & Tickets Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string | `도쿄` | What you would type into MyRealTrip's search box: a city or country (e.g. 도쿄, Tokyo, 방콕, Paris, 제주) or a keyword (e.g. 후지산 투어, Disneyland). Korean names match best. Not needed when you set `searchUrl`. |
| `searchUrl` | string | – | Full URL of a MyRealTrip '투어·티켓' (tours & tickets) search results page, e.g. https://www.myrealtrip.com/search?q=도쿄&tab=tour&selected=category%3Atours. Set the search and filters on MyRealTrip, then paste the URL here. When given, it overrides `search`, the dates and all filters. |
| `maxItems` | integer | `100` | Maximum number of tours, tickets and activities to scrape. |
| `dateFrom` | string | – | Only activities bookable on this date (YYYY-MM-DD). Combine with `dateTo` for a date range of up to 28 days. Leave empty to ignore availability. |
| `dateTo` | string | – | Last day of the date range (YYYY-MM-DD), on or after `dateFrom`. Leave empty to search a single day. |
| `sortBy` | string | `recommended` | Order of the results, as on MyRealTrip's search page. The price orders use the price before the discount. One of `recommended`, `best_selling`, `price_low_to_high`, `price_high_to_low`, `rating_high_to_low`, `newest`. |
| `category` | string | `all` | Only activities of this category. A product can be in several categories, so its main category in the output can be another one. One of `all`, `tours`, `dining`, `admission`, `beauty_wellness`, `activities`, `transport`, `experience_class`, `travel_gear`, `connectivity`, `photo_snap`, `rental_service`, `kids_family`. |
| `minPrice` | integer | – | Lowest price per person in Korean won, before the discount. The discounted price in the output can be lower. |
| `maxPrice` | integer | – | Highest price per person in Korean won, before the discount. |
| `minRating` | string | `any` | Only activities with at least this review rating (out of 5). One of `any`, `4`, `5`. |
| `bookingOption` | string | `any` | Only activities with this booking benefit. One of `any`, `instant_confirmation`, `free_cancellation`, `lowest_price_guarantee`, `top_seller`. |
| `duration` | array | – | Only activities of any of these lengths. Any of `up_to_2_hours`, `2_to_4_hours`, `4_to_6_hours`, `6_to_12_hours`, `over_12_hours`, `1_night`, `2_nights`, `3_nights`, `4_plus_nights`. |
| `guideLanguages` | array | – | Only tours guided in any of these languages. Any of `korean`, `english`, `spanish`, `german`, `french`, `chinese`, `japanese`. |
| `startTimes` | array | – | Only tours starting at any of these times of day. Any of `early_morning`, `morning`, `afternoon`, `late_afternoon`, `various`. |
| `groupSize` | array | – | Only tours of any of these group types. Any of `private`, `small_group`, `large_group`. |
| `tourTransport` | array | – | Only tours that move around in any of these ways. Any of `van`, `walking`, `public_transport`, `other`. |
| `itinerary` | array | – | Only tours with this many main stops. Any of `one_stop`, `two_stops`, `three_plus_stops`. |
| `tourArea` | array | – | Only tours in the city or to the suburbs. Any of `city`, `suburbs`. |
| `ticketTypes` | array | – | Only tickets of any of these types. Any of `e_ticket`, `book_after_purchase`, `exchange_for_physical_ticket`, `delivery`. |
| `ticketPickup` | array | – | Only products picked up in any of these ways (e.g. SIM cards, passes). Any of `e_ticket`, `airport`, `delivery`, `store`. |
| `extras` | array | – | Only activities that include any of these extras. Any of `admission_included`, `meal_included`, `alcohol_included`, `drinks_included`, `pickup`, `drop_off`, `wheelchair_accessible`, `child_car_seat`, `child_friendly`, `costume_change`, `original_photos`, `video`. |
| `priorityEntry` | boolean | `false` | Only tickets with skip-the-line / priority entry. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
A value the site does not show is `null` or empty.

| Field | Type | Description | Example |
|---|---|---|---|
| `activityId` | integer | MyRealTrip product ID. | `3887547` |
| `name` | string | Product title, as on MyRealTrip (usually Korean). | `도쿄 후지산 핵심코스 1일 버스투어 (한국어 가이드,센겐공원,가와구치호,오시노 핫카이)` |
| `url` | string | Link to the product page. | `https://experiences.myrealtrip.com/products/3887547` |
| `category` | string | Category shown on the search card, in Korean, e.g. 투어. When the search matches no city, the city comes first, e.g. 도쿄 ∙ 투어. | `투어` |
| `categoryCode` | string | Code of the main category, e.g. tours or admission. | `tours` |
| `position` | integer | Place in the search results, starting at 1. Ads are not counted. | `1` |
| `image` | string | URL of the main photo. | `https://dry7pvlp22cox.cloudfront.net/mrt-images-prod/2024/11…` |
| `images` | array | URLs of all photos on the search card. | `https://dry7pvlp22cox.cloudfront.net/mrt-images-prod/2024/11…` |
| `city` | string | City in English. | `Tokyo` |
| `cityKorean` | string | City in Korean. | `도쿄` |
| `country` | string | Country in English. | `Japan` |
| `countryCode` | string | ISO code of the country, e.g. JP. | `JP` |
| `rating` | number | Average review rating, up to 5. Null without reviews. | `4.9` |
| `reviewCount` | integer | Number of reviews. | `4196` |
| `wishlistCount` | integer | Number of wishlist saves. | `12659` |
| `isTopSeller` | boolean | True when the seller has the top-rated badge (우수판매자). | `true` |
| `price` | number | Price per person after the discount, in KRW. | `45947` |
| `discountPercent` | number | Discount in percent. Null when no discount is shown. | `3` |
| `priceCurrency` | string | Currency of the price, always KRW. | `KRW` |
| `instantConfirmation` | boolean | True when the booking is confirmed at once (즉시 확정). | `true` |
| `freeCancellation` | boolean | True when the product has the free cancellation badge (무료취소). | `false` |
| `lowestPriceGuarantee` | boolean | True when the product has the lowest price badge (최저가보장). | `false` |
| `tags` | array | All badges on the search card, in Korean. | `즉시 확정` |
| `attributes` | array | Details such as duration, guide language and transport, in Korean. Fewer, sometimes none, when the search matches no city: no guide languages, included extras, tour types or photo shoot details. | `버스/택시투어` |
| `search` | string | Search text used, also when it came from a search URL. | `도쿄` |
| `dateFrom` | string | First day of the date filter (YYYY-MM-DD). Null without dates. | `2027-03-08` |
| `dateTo` | string | Last day of the date filter (YYYY-MM-DD). Null without dates. | `2027-03-14` |
| `scrapedAt` | string | Time of scraping, ISO 8601 in UTC. | `2026-12-23T22:54:59Z` |
