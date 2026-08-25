# CoinMarketCap New Coins Scraper

> Track newly listed cryptocurrencies on CoinMarketCap with price, volume, and market cap data

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C7B7?style=for-the-badge&logo=apify)](https://apify.com/george.the.developer/coinmarketcap-new-coins-scraper?fpr=bbquoh)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/the-ai-entrepreneur-ai-hub/coinmarketcap-scraper)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

---

## Overview

CoinMarketCap New Coins Scraper monitors and extracts data on newly listed cryptocurrencies. Get early intelligence on new token listings with price data, trading volume, market cap, blockchain info, and exchange availability. Essential for crypto traders and researchers who need to spot opportunities first.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white) ![Crawlee](https://img.shields.io/badge/Crawlee-00C7B7?style=flat&logo=apify&logoColor=white) ![Cheerio](https://img.shields.io/badge/Cheerio-E88C1F?style=flat&logo=javascript&logoColor=white) ![Apify](https://img.shields.io/badge/Apify_SDK-00C7B7?style=flat&logo=apify&logoColor=white)

---

## Architecture

```mermaid
graph LR
    A["Input: Listing Type / Filters"] --> B["Crawlee Engine"]
    B --> C["CoinMarketCap"]
    C --> D["Data Extraction"]
    D --> E["Clean & Structure"]
    E --> F["Output: JSON/CSV"]

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style B fill:#6366f1,stroke:#4338ca,color:#ffffff
    style C fill:#f97316,stroke:#c2410c,color:#ffffff
    style D fill:#8b5cf6,stroke:#6d28d9,color:#ffffff
    style E fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style F fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as CoinMarketCap New Coins Scraper
    participant T as CoinMarketCap
    participant D as Apify Dataset

    U->>A: Provide input (Listing Type / Filters)
    A->>A: Validate & configure
    A->>T: Navigate & extract data
    T-->>A: Raw HTML / JSON
    A->>A: Parse, clean & deduplicate
    A->>D: Store structured results
    D-->>U: Download JSON / CSV / Excel
```

**Step-by-step:**

1. **Input Validation** — Your configuration is validated and the scraping session is initialized with optimal proxy settings
2. **Smart Crawling** — Crawlee manages request queues, retries, and proxy rotation automatically for maximum reliability
3. **Data Extraction** — Structured data is parsed from each page using optimized selectors and anti-detection measures
4. **Deduplication** — Results are deduplicated and cleaned to ensure high data quality with no duplicates
5. **Output Delivery** — Clean, structured data is saved to your Apify dataset for download or API access

---

## Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `listingType` | `String` | Type: recently_added, trending, gainers, losers |
| `maxCoins` | `Number` | Maximum coins to extract |
| `minMarketCap` | `Number` | Minimum market cap filter |
| `blockchain` | `String` | Filter by blockchain: ethereum, solana, bsc |
| `minVolume24h` | `Number` | Minimum 24h trading volume |

### Input Example

```json
{
  "listingType": "recently_added",
  "maxCoins": 50,
  "minMarketCap": 100000,
  "blockchain": "ethereum",
  "minVolume24h": 50000
}
```

---

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Cryptocurrency name |
| `symbol` | `String` | Ticker symbol |
| `price` | `Number` | Current USD price |
| `marketCap` | `Number` | Market capitalization |
| `volume24h` | `Number` | 24-hour trading volume |
| `change24h` | `Number` | 24-hour price change percentage |
| `blockchain` | `String` | Native blockchain network |
| `dateAdded` | `String` | CoinMarketCap listing date |
| `exchanges` | `Array` | Trading exchanges |

### Output Example

```json
{
  "name": "DeFi Protocol X",
  "symbol": "DPX",
  "price": 0.0234,
  "marketCap": 2340000,
  "volume24h": 890000,
  "change24h": 145.3,
  "blockchain": "Ethereum",
  "dateAdded": "2026-03-12",
  "exchanges": [
    "Uniswap",
    "Gate.io"
  ]
}
```

---

## Use Cases

- **Early Token Discovery** — Get notified about new cryptocurrency listings before the crowd
- **Trading Signals** — Monitor volume spikes and price changes on newly listed tokens
- **Research and Due Diligence** — Collect comprehensive data on new projects for investment analysis
- **Portfolio Monitoring** — Track performance of recently added cryptocurrencies

---

## Data Flow

```mermaid
flowchart TD
    subgraph Input
        A["Listing Type / Filters"] --> B[Proxy Configuration]
        B --> C[Max Results & Filters]
    end
    subgraph Processing
        D[Smart Request Queue] --> E[Anti-Bot Handling]
        E --> F[Data Extraction]
        F --> G[Deduplication & Cleaning]
    end
    subgraph Output
        H[JSON Dataset] --> I[CSV Export]
        I --> J[API Access]
    end
    Input --> Processing --> Output

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style G fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style J fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## Pricing

This actor uses Apify's **Pay-Per-Event** pricing. You only pay for what you use.

| Event | Price | Description |
|-------|-------|-------------|
| `coin-extracted` | $0.004 | Per cryptocurrency data point extracted |
| `alert-generated` | $0.002 | Per new listing alert triggered |

> Free tier available on Apify. No credit card required to start.

---

## Getting Started

### Run on Apify Console

1. Go to [CoinMarketCap New Coins Scraper on Apify Store](https://apify.com/george.the.developer/coinmarketcap-new-coins-scraper?fpr=bbquoh)
2. Click **"Try for free"**
3. Configure your input parameters
4. Click **"Start"** and wait for results
5. Download your data as JSON, CSV, or Excel

### Run via API

```bash
curl -X POST "https://api.apify.com/v2/acts/george.the.developer~coinmarketcap-new-coins-scraper/runs" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -d '{"listingType":"recently_added","maxCoins":50,"minMarketCap":100000,"blockchain":"ethereum","minVolume24h":50000}'
```

### Run with Python

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("george.the.developer/coinmarketcap-new-coins-scraper").call(
    run_input={
    "listingType": "recently_added",
    "maxCoins": 50,
    "minMarketCap": 100000,
    "blockchain": "ethereum",
    "minVolume24h": 50000
}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime environment |
| **Crawlee** | Web scraping and crawling framework |
| **Cheerio** | Fast HTML parsing and data extraction |
| **Apify SDK** | Actor lifecycle, storage, and proxy management |

---

## Related Actors

More data extraction tools by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh):

- [Reddit Scraper Pro](https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh) — Extract posts, comments, user profiles, and subreddit data from Reddit at scale 
- [AI Training Data Scraper](https://apify.com/george.the.developer/ai-training-data-scraper?fpr=bbquoh) — Collect structured, clean datasets from the web purpose-built for training machi
- [Influencer Marketing Intel](https://apify.com/george.the.developer/influencer-marketing-intel?fpr=bbquoh) — Discover and analyze social media influencers with engagement metrics, audience 
- [Google Maps Leads & Website Audit](https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh) — Extract business leads from Google Maps with automated website audits for contac
- [App Review Pain Miner](https://apify.com/george.the.developer/app-review-pain-miner?fpr=bbquoh) — Extract and analyze app store reviews to discover user pain points, feature requ

[View all actors on Apify Store >>>](https://apify.com/george.the.developer?fpr=bbquoh)

---

## Support

- **Apify Store**: [https://apify.com/george.the.developer/coinmarketcap-new-coins-scraper?fpr=bbquoh](https://apify.com/george.the.developer/coinmarketcap-new-coins-scraper?fpr=bbquoh)
- **GitHub Issues**: [Report a bug](https://github.com/the-ai-entrepreneur-ai-hub/coinmarketcap-scraper/issues)
- **Author**: [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*Built with Crawlee and the Apify SDK by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh). Star this repo if you find it useful!*
