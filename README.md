# Google Maps Auto Repair Leads

Scrape Google Maps for auto repair shops by service type and city — with the emails and phone numbers auto repair shops publish on their own websites. Built for auto-parts suppliers, repair-shop franchise recruiters, parts and equipment vendors, shop-management software sellers and local-marketing agencies selling to auto repair shops.

Pull **contactable leads for auto repair shops** — auto repair shops, car repair garages, auto body shops and mechanics — straight from Google Maps, with the public contact details from each shop's own website attached.

You get one structured record per auto repair shop: **place data** (name, category, address, phone, website, rating, review count) **plus the contacts published on the shop's website** — emails, phone numbers and social profile links. The input comes prefilled with an auto repair pack covering Austin, Seattle, Portland, San Francisco, Denver, Chicago, New York and Los Angeles, and the proxy country is prefilled to **US**.

Built for **people who sell to auto repair shops** — auto-parts and equipment suppliers, franchise-development teams, parts vendors, shop-management software sellers, local-marketing agencies — and for anyone building a prospect list of auto repair shops with working contact details. Auto repair shops publish contact details at high rates (they want clients and suppliers to reach them), which is a good fit for this engine's contact-extraction design: in this engine's Madrid restaurant test (`restaurante en Madrid`, 15 places), **12 of 15 business websites yielded a public contact (80.0%) and 7 yielded an email (46.7%)**, and the same 80.0% contact rate was measured again in an Austin test.

## Quickstart

Default input — eight auto repair shop searches across eight cities; swap in your own shop types and cities:

```json
{
  "searchTerms": [
    "auto repair shop in Austin",
    "car repair in Seattle",
    "auto body shop in Portland",
    "mechanic in San Francisco",
    "auto repair shop in Denver",
    "car repair in Chicago",
    "auto body shop in New York",
    "mechanic in Los Angeles"
  ],
  "maxPlaces": 200,
  "extractContacts": true,
  "proxyCountry": "US"
}
```

One shop type + one city per term, written exactly as a client would type it into Maps. To cover several markets, duplicate the pack per city. To go deep on one shop type (say, every auto body shop in a metro), keep a single term and raise `maxPlaces`. Auto repair shops are deduplicated by Google place ID across all terms, so overlapping terms never double-charge you.

**Search wording that works well on Maps:** `auto repair shop`, `car repair`, `auto body shop`, `mechanic`, `oil change`, `tire shop`, `brake repair`, `transmission repair`.

## Use cases

- **Auto-parts prospecting** — auto repair shops by type (auto repair shops, car repair garages, auto body shops, mechanics) with working contacts.
- **Franchise development** — independent auto repair shops publishing contact details are auto repair shops a franchise brand can talk to.
- **Prioritise by reputation** — rating and review count on every record.
- **Multi-city coverage** — the prefilled pack spans eight US metros; duplicate it per market.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Place scraped** | **$0.004 / auto repair shop** | For every auto repair shop record in the dataset |
| **Lead scraped** | **$0.10 / lead** | **Only** when the shop's website yields at least one public email or phone (`contactFound: true`) |

No contact found → no lead charge. No website → no lead charge. You never pay the premium for an empty record.

## How it works

1. **Maps phase (browser).** For each search term, the Actor opens `google.com/maps/search/<term>` in Chromium through Apify Proxy (residential by default, exit IP pinned to the US unless you change `proxyCountry`), dismisses the Google consent dialog if shown, scrolls the results feed and harvests every result card. It then navigates to each place page directly and reads the detail panel. Places are deduplicated by Google place ID across all search terms.
2. **Contact phase (plain HTTP, no browser).** For every auto repair shop with a website, the Actor fetches the homepage plus up to 3 likely contact pages (discovered from the homepage's own links — `/contact`, `/about`, `/join`, …) and extracts:
   - **emails** — `mailto:` links first, then a text pass with placeholder / image-filename / tracker-address filtering and light de-obfuscation (`name [at] domain [dot] com`);
   - **phones** — `tel:` links first, then a conservative text pass;
   - **social links** — Facebook, Instagram, LinkedIn, Twitter/X, YouTube profile URLs (share/intent/post URLs excluded).

   Websites shared by several locations (multi-location auto repair shops) are fetched once.

If Google serves its bot-detection "sorry" page for a search (rare through residential IPs), the Actor detects it, marks that term `BLOCKED_BY_GOOGLE` in the run metrics and finishes honestly with whatever it has — it does not crash or fabricate results.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `searchTerms` | string array | eight-term auto repair pack (Austin / Seattle / Portland / San Francisco / Denver / Chicago / New York / Los Angeles) | One shop type + one city per term, typed exactly as in Google Maps. |
| `maxPlaces` | integer | `200` | Cap on unique auto repair shops across all terms (max 1000). |
| `extractContacts` | boolean | `true` | Turn off for place data only (no lead events are charged). |
| `proxyGroup` | string | `RESIDENTIAL` | Apify Proxy group for the Maps browser phase. Residential is strongly recommended. |
| `proxyCountry` | string | `US` | Exit-IP country. Prefilled to the US; change only when retargeting the pack to another market. |
| `useApifyProxy` | boolean | `true` | Off only for local diagnostics. |

## Output — one record per auto repair shop

| Field | Description |
|---|---|
| `name` | Auto repair shop name. |
| `category` | e.g. "Auto repair shop", "Auto body shop" (renders in the exit IP's Google UI language — English with `proxyCountry: US`). |
| `address` | Address as shown on Maps. |
| `phone` | Phone as shown on Maps (website phones are in `_contact.phones`). Every record with a Maps listing phone is callable even without a website hit. |
| `website` | Website URL listed on Maps, or `null`. |
| `rating` / `reviewsCount` | Rating and review count from Maps — your prioritisation signal (a 4.9-star auto repair shop with 800 reviews is a different prospect from a 3.8 with 12). |
| `mapsUrl` | Link to the place on Google Maps. |
| `featureId` | Maps feature id (`0x…:0x…`). |
| `placeId` | Google `ChIJ…` place id — the deduplication key. |
| `searchTerm` | Which search produced this auto repair shop. |
| `contactFound` | `true` when the website yielded ≥ 1 email or phone (the **lead** condition). |
| `_contact` | `{ website, emails[], phones[], socialLinks[], pagesFetched[] }`, or `null` when the auto repair shop has no website. |

A run summary (auto repair shops found, websites visited, contact and email hit rates, per-search states such as `RENDERED` / `BLOCKED_BY_GOOGLE`) is stored in the key-value store record `metrics` and printed at the end of the run log.

### Sample record (real output)

From the pre-publish test run (`auto repair shop in Austin`, 10-place cap): **10 auto repair shops returned, all 10 with websites, 9 with a public contact found on their own website — a 90.0% contact rate (3 of the 10 with an email, 30.0%).** One of the 10, verbatim:

```json
{
  "name": "Juke Auto",
  "category": "Auto repair shop",
  "address": "924 Shady Ln, Austin, TX 78702",
  "phone": "512) 385-5853",
  "website": "https://www.jukeauto.com/",
  "rating": 4.6,
  "reviewsCount": 1110,
  "mapsUrl": "https://www.google.com/maps/place/Juke+Auto/data=!4m7!3m6!1s0x8644b6803e867453:0x2913a931163db5cf!8m2!3d30.2589491!4d-97.694212!16s%2Fg%2F1tg_xg_g!19sChIJU3SGPoC2RIYRz7U9FjGpEyk?authuser=0&hl=en&g_ep=EgoyMDI2MTEyMy4wIJJjKgBIAVAD&rclk=1",
  "featureId": "0x8644b6803e867453:0x2913a931163db5cf",
  "placeId": "ChIJU3SGPoC2RIYRz7U9FjGpEyk",
  "searchTerm": "auto repair shop in Austin",
  "contactFound": true,
  "_contact": {
    "website": "https://www.jukeauto.com/",
    "emails": [
      "juke@jukeauto.com"
    ],
    "phones": [
      "15123855853",
      "+15123855853",
      "5123855853"
    ],
    "socialLinks": [
      "https://www.facebook.com/jukeautomotive"
    ],
    "pagesFetched": [
      "https://www.jukeauto.com/",
      "https://www.jukeauto.com/contact-us/",
      "https://www.jukeauto.com/contact-us"
    ]
  }
}
```

The email came from the shop's own site (homepage + `/contact-us/` fetched) — the contact-path discovery working end to end. The phone matches the one shown on Maps, listed in normalized variants. The same engine measured an 80.0% contact rate in its Madrid and Austin restaurant tests (12 of 15 each), so the auto repair figure sits above the expected range — auto repair shops publish contacts at high rates. Elsewhere in the same run, six shops yielded phones but no email — they still count as leads, since the lead condition is email OR phone; the one shop with no contact found (Flamingo Automotive) was not charged as a lead.

**Cost per lead, in plain numbers:** a 200-shop run costs $0.80 in place events. At this build's measured 90.0% contact rate, 180 of the 200 would also carry the $0.10 lead charge ($18.00) — roughly $0.104 per usable lead, all-in. The lead charge applies only to shops whose website yields a public contact. Every run's summary reports its actual hit rate, so you can price your territory list from real numbers, not promises.

## Run it on a schedule

Auto repair shops open, merge and move constantly. Run this Actor on a monthly schedule per shop type and city, and diff the fresh list against the last one.

## FAQ

**Multi-location auto repair shops — do I get duplicates?** Two kinds, two answers. The *same auto repair shop* surfaced by several of your search terms is deduplicated by Google place ID before anything is pushed or charged — you never pay twice for one auto repair shop. *Different locations* of an auto repair shop are separate records on purpose: each location has its own phone, its own reviews and usually its own manager, and for territory selling the location is the buying unit. If several locations share one shop website, that site is fetched once and its public contact may appear on each location's record — filter by website domain if you want one row per auto repair shop.

**Do you charge for duplicates?** No. Deduplication by place ID happens before pushing and charging.

**What if an auto repair shop has no website?** You get the place record (with the Maps phone, if listed) and pay only the $0.004 place event. For auto-parts suppliers, those records are a campaign of their own — an auto repair shop with no website is exactly who a web-design or shop-software pitch is for.

**Can I use it from the API / n8n / Make / Zapier?** Yes — like every Apify Actor it runs via the Apify API and the official integrations. Send the input JSON, read the default dataset when the run finishes. Run it on a schedule to rebuild a city's garage list monthly and diff against last month's for new openings and closures.

**Which countries are supported?** Anywhere Google Maps has listings. This pack is tuned for the US (auto repair shop terms, `proxyCountry: US`); for another market, change the cities in the terms and the `proxyCountry` code to match.

## Limitations (stated plainly)

- **DOM-based extraction.** Google Maps changes its markup regularly; the Actor leans on the most stable hooks available (`div[role="feed"]`, `data-item-id` attributes, the panel `h1`), but a field coming back `null` usually means a selector drifted, not that the data does not exist. Report it and it gets fixed.
- **Website fetching is plain HTTP.** A minority of sites block datacenter IPs or hide contacts behind JavaScript; those come back with empty `_contact` arrays and are **not** charged as leads.
- **Text-derived phones can include false positives.** `tel:`-link phones are reliable; treat text-only numbers as unverified.
- **Public data only.** The Actor collects contact details that auto repair shops publish on Google Maps and on their own websites. It does not access private data. What you may do with a business's public contact details depends on your jurisdiction's marketing rules — use the output for research, enrichment and consented outreach, and take your own advice before running cold campaigns.

## Support

Questions, auto-repair-pack requests, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor saved you a morning of manual list-building, please leave a review — it helps other auto-parts suppliers find it.*

---

## More from Apitory

Same family, different cut:

- [Google Maps Contacts & Leads](https://github.com/Apitory/google-maps-contacts) — run it on Apify: https://apify.com/apitory/google-maps-contacts
- [Google Maps Home Services Leads](https://github.com/Apitory/google-maps-home-services-leads) — run it on Apify: https://apify.com/apitory/google-maps-home-services-leads
- [Google Maps Dentist Leads](https://github.com/Apitory/google-maps-dentist-leads) — run it on Apify: https://apify.com/apitory/google-maps-dentist-leads
- [Google Maps Lead Extractor for Spain](https://github.com/Apitory/leads-negocios-google-maps) — run it on Apify: https://apify.com/apitory/leads-negocios-google-maps
- [Google Maps Real Estate Lead Extractor](https://github.com/Apitory/google-maps-real-estate-leads) — run it on Apify: https://apify.com/apitory/google-maps-real-estate-leads
- [Google Maps Business Contacts for Germany](https://github.com/Apitory/firmen-kontakte-google-maps) — run it on Apify: https://apify.com/apitory/firmen-kontakte-google-maps
- [Google Maps Restaurant & Hospitality Leads](https://github.com/Apitory/google-maps-restaurant-leads) — run it on Apify: https://apify.com/apitory/google-maps-restaurant-leads
- [Google Maps Law Firm Leads](https://github.com/Apitory/google-maps-law-firm-leads) — run it on Apify: https://apify.com/apitory/google-maps-law-firm-leads
- [Google Maps Coffee Shop Leads](https://github.com/Apitory/google-maps-coffee-shop-leads) — run it on Apify: https://apify.com/apitory/google-maps-coffee-shop-leads
- [Google Maps Gym Leads](https://github.com/Apitory/google-maps-gym-leads) — run it on Apify: https://apify.com/apitory/google-maps-gym-leads
- [Google Maps Salon Leads](https://github.com/Apitory/google-maps-salon-leads) — run it on Apify: https://apify.com/apitory/google-maps-salon-leads

- [Google Maps Vet Leads](https://github.com/Apitory/google-maps-vet-leads) — run it on Apify: https://apify.com/apitory/google-maps-vet-leads

- [Google Maps Hotel Leads](https://github.com/Apitory/google-maps-hotel-leads) — run it on Apify: https://apify.com/apitory/google-maps-hotel-leads

- [Google Maps France Leads](https://github.com/Apitory/google-maps-france-leads) — run it on Apify: https://apify.com/apitory/google-maps-france-leads

- [Google Maps Italy Leads](https://github.com/Apitory/google-maps-italy-leads) — run it on Apify: https://apify.com/apitory/google-maps-italy-leads

- [Google Maps No-Website Leads](https://github.com/Apitory/google-maps-no-website-leads) — run it on Apify: https://apify.com/apitory/google-maps-no-website-leads

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
