**[Bing Images Scraper](https://apify.com/dz_omar/bing-images-scraper?fpr=smcx63)** searches **Bing Images** for any keyword and returns every matching image: the **full-size image URL**, the Bing thumbnail, the source page, the title and description, and the image's **width and height**. Filter by size, type, layout, color, license and date, and collect **thousands of images per search** instead of the roughly 500 Bing shows for a single query.

Perfect for **AI and computer-vision teams** building image datasets, **designers and marketers** sourcing visual references, and **SEO and brand-monitoring teams** tracking where images rank, without an API key or a Bing account.

## What does Bing Images Scraper do?

Give it one or more search queries and it returns a clean, de-duplicated list of Bing image results, ready for JSON, CSV or Excel.

- **Image URLs at scale** — full-size URLs plus thumbnails and the page each image was found on.
- **Past Bing's ~500-image limit** — ask for 2,000 or 5,000 images and the Actor keeps going automatically, without duplicates, and every image still matches your query and your filters.
- **Bing's own filters** — size (or a minimum width and height), image type, layout, color, people, date and license.
- **Region and safety** — 18 markets and all three SafeSearch levels.
- **Dimensions included** — width and height for each image, so you can filter your dataset without downloading a single file.

### What data can you extract from Bing Images?

| Category | Fields |
|---|---|
| Image | `murl` (full-size image URL), `turl` (thumbnail URL), `md5`, `mid`, `cid` |
| Source | `purl` (page the image was found on), `_meta.domain`, `_meta.source_url` (Bing's page for the image) |
| Text | `t` (title), `desc` (description) |
| Size | `_meta.width`, `_meta.height` |
| Search context | `_meta.query`, `_meta.position`, `_meta.cell`, `_meta.market`, `_meta.safe_search`, `_meta.scraped_at` |

The record Bing returns for each image is delivered as it is, with only Bing's search-highlight markers removed from titles and descriptions. Everything the Actor adds sits under `_meta`.

### Why use Bing Images Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure. A run of 100 images finishes in well under a minute, and a 5,000-image run in about ten minutes.

## How to scrape Bing Images

1. Open Bing Images Scraper in Apify Console.
2. Type your keywords into **Search queries**, one per line (for example `red car`).
3. Set **Max images per search**. Start small: `100`.
4. Optionally narrow the search with the image filters (size, type, layout, color, license, date).
5. Click **Start** and wait for the run to finish.
6. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Bing Images?

You pay per image delivered. An image is never charged twice within a search, and notices (a search with no results, for example) are never charged.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Image extracted | $0.0025 | $0.0020 | $0.0016 | $0.0012 |

- **1,000 images** cost about **$2.50** at the highest tier price and **$1.20** on GOLD.
- Test with `maxResults: 10` first.
- Set a maximum cost per run in Apify and the Actor sizes the search to fit it.

## Input and output examples

### Input

```json
{
    "queries": ["red car"],
    "maxResults": 2000,
    "imageType": "photo",
    "minWidth": 1920,
    "minHeight": 1080,
    "market": "us",
    "safeSearch": "moderate"
}
```

| Input value | What it does |
|---|---|
| `queries` | Each keyword is searched separately; duplicates are removed. |
| `maxResults` | Images per search (not a global total). `0` collects everything Bing returns. |
| `splitLargeSearches` | On by default. Goes past Bing's ~500-image limit when you ask for more. |
| `size`, `imageType`, `layout`, `color`, `people`, `datePosted`, `license` | Bing's image filters. Leave on `any` for no restriction. |
| `minWidth`, `minHeight` | Exact minimum size in pixels. Every image is checked, so nothing smaller is delivered or charged. |
| `market`, `safeSearch` | Where Bing searches from, and how strictly it filters adult images. |

### Output

Each image is one record. Two real results for `red car`:

```json
[
    {
        "sid": "",
        "cturl": "",
        "cid": "khB7mYDh",
        "purl": "https://storage.googleapis.com/dodwkwtyszrcne/red-car-pictures-hd.html",
        "murl": "https://wallup.net/wp-content/uploads/2016/01/4270-Aston_Martin-car-red_cars.jpg",
        "turl": "https://ts4.mm.bing.net/th?id=OIP.khB7mYDhxl-GBTasq8jdgQHaEo&pid=15.1",
        "md5": "92107b9980e1c65f860536acabc8dd81",
        "shkey": "FliywhjLHIHA0j9TA/NMkkmyoVwgJrghK4gBrY7wBco=",
        "t": "Red Car Pictures Hd at Miguelina Cotten blog",
        "mid": "72E2EA19DDFA58B3FCAB7A4EBC1DD952116CD403",
        "desc": "Red Car Pictures Hd at Miguelina Cotten blog",
        "_meta": {
            "type": "image",
            "query": "red car",
            "position": 2,
            "page": 1,
            "cell": "all",
            "width": 1920,
            "height": 1200,
            "domain": "storage.googleapis.com",
            "market": "us",
            "safe_search": "moderate",
            "scraped_at": "2026-11-08T11:45:41Z",
            "source": "bing-images-scraper",
            "source_url": "https://www.bing.com/images/search?view=detailV2&ccid=khB7mYDh&id=72E2EA19DDFA58B3FCAB7A4EBC1DD952116CD403&thid=OIP.khB7mYDhxl-GBTasq8jdgQHaEo&mediaurl=https%3a%2f%2fwallup.net%2fwp-content%2fuploads%2f2016%2f01%2f4270-Aston_Martin-car-red_cars.jpg&exph=1200&expw=1920&q=red+car&FORM=IRPRST&selectedIndex=1&itb=0&adlt=moderate"
        }
    },
    {
        "sid": "",
        "cturl": "",
        "cid": "sCslx2G4",
        "purl": "https://wallpapercave.com/red-cars-wallpapers",
        "murl": "https://wallpapercave.com/wp/wp2422275.jpg",
        "turl": "https://ts2.mm.bing.net/th?id=OIP.sCslx2G4R-X6Z79CAdOCWwHaEK&pid=15.1",
        "md5": "b02b25c761b847e5fa67bf4201d3825b",
        "shkey": "bSIWAFA9W9bF14/fuAWe7qpVR7uPgoOpR5PMDCYz5FI=",
        "t": "Red Cars Wallpapers - Wallpaper Cave",
        "mid": "F0A3018929349CCB948865A4B3C7E2BC4525FA8D",
        "desc": "Red Cars Wallpapers - Wallpaper Cave",
        "_meta": {
            "type": "image",
            "query": "red car",
            "position": 6,
            "page": 1,
            "cell": "all",
            "width": 1920,
            "height": 1080,
            "domain": "wallpapercave.com",
            "market": "us",
            "safe_search": "moderate",
            "scraped_at": "2026-11-27T18:04:39Z",
            "source": "bing-images-scraper",
            "source_url": "https://www.bing.com/images/search?view=detailV2&ccid=sCslx2G4&id=F0A3018929349CCB948865A4B3C7E2BC4525FA8D&thid=OIP.sCslx2G4R-X6Z79CAdOCWwHaEK&mediaurl=https%3a%2f%2fwallpapercave.com%2fwp%2fwp2422275.jpg&exph=1080&expw=1920&q=red+car&FORM=IRPRST&selectedIndex=5&itb=0&adlt=moderate"
        }
    }
]
```

(In the example, the long `source_url` is shortened by removing Bing's session parameters; the Actor returns the link exactly as Bing gives it.)

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Bing Copilot AI Mode Scraper](https://apify.com/dz_omar/bing-copilot-ai-mode-scraper?fpr=smcx63)** | Answers & Citations |
| **[Bing Reverse Image Search](https://apify.com/dz_omar/bing-reverse-image-search?fpr=smcx63)** | Similar Images, Pages & OCR |
| **[Bing Flights Scraper](https://apify.com/dz_omar/bing-flights-scraper?fpr=smcx63)** | Prices, Itineraries & Explore Deals |
| **[Google Ads Scraper](https://apify.com/dz_omar/google-ads-scraper?fpr=smcx63)** | Google Ads Transparency Center ads by advertiser or domain: creatives, regions & impressions |
| **[Yandex Reverse Image Search](https://apify.com/dz_omar/yandex-reverse-image-search?fpr=smcx63)** | File Upload, OCR & All Regions |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Bing Images?

The Actor collects publicly available search results, the same ones anyone sees in a browser, and respects the source's limits. Image URLs point to content owned by other people, so check the license and your local rules (including GDPR and CCPA where personal data is visible in an image) before reusing anything. This is not legal advice.

### Do I need a Bing or Microsoft account or an API key?

No. Bing Images Scraper works from keywords alone. Microsoft retired the Bing Image Search API in 2025; this Actor needs no Azure key.

### How many images can I get for one search?

Bing itself ends a single search after roughly 500 images. With **Go beyond Bing's ~500-image limit** switched on (the default) the Actor continues automatically; in testing, single keywords returned 2,500 or more distinct images. Very narrow searches run out sooner, and the Actor stops as soon as Bing has nothing new to give.

### Does it download the images?

No. It returns image URLs, thumbnails, sizes and source pages. Download the files you need from those URLs, or pair it with your own pipeline.

### Does the license filter guarantee I can reuse an image?

No. Bing's license filter reflects what the source page declares to Bing. Always confirm the license at the source before reusing an image.

### Why is a width or height empty?

Bing occasionally shows no size for an image. The field is then `null`; the image is still delivered and billed as normal, and because its size cannot be checked it is not removed by a minimum width or height.

### What does SafeSearch "Off" return?

Exactly what Bing returns with SafeSearch off, which can include explicit images for some queries. The default is Moderate.

### Can I use Bing Images Scraper in Make, Zapier, n8n or my own code?

Yes. Use Apify's integrations, webhooks, the API or the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

The Actor saves its progress and picks up where it left off, without repeating or re-charging images it has already delivered.

### Why did my run return fewer images than I asked for?

| Situation | What you see | What to do |
|---|---|---|
| Bing has no more images for that query and filters | The run ends early with a smaller dataset | Loosen a filter or broaden the query |
| A search returns nothing | One notice record with `_meta.type: "no_results"` (not charged) | Try different keywords or another market |
| Bing returns images smaller than your minimum width or height | They are skipped and never charged; if none qualify you get a `no_results` notice | Lower the minimum |
| Bing answers with results it has already given | The Actor asks again on a fresh connection, so this normally heals itself | If a run still ends early, run it again |
| Several filters are combined | Bing may have only a handful of matches, so the dataset is small | Loosen one filter |
| The run reached its time limit | One notice record with `_meta.type: "time_limit"` | Raise the run timeout, or lower `maxResults`, and run again |
| Your maximum cost per run was reached | The run stops after the last image it charged for | Raise the maximum cost per run |

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — no storage of personal information or unauthorized data collection.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Microsoft or Bing is implied.

---

*Bing Images Scraper — by FlowExtract API. Turn any website into structured data.*
