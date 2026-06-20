[Footlocker Scraper](https://apify.com/dazzling_quantifier/footlocker-scraper?fpr=data)

# Footlocker Product Scraper

Scrape product data from Footlocker across **4 European countries**. Extract prices, availability, sizes, colors, and more.

## Supported Countries

| Country | Code | Currency | Domain |
| --- | --- | --- | --- |
| United Kingdom | `uk` | GBP | footlocker.co.uk |
| Germany | `de` | EUR | footlocker.de |
| France | `fr` | EUR | footlocker.fr |
| Netherlands | `nl` | EUR | footlocker.nl |

## Features

- Scrape men's, women's, and kids' products
- Shoes, clothing, and accessories categories
- Current and original prices with automatic discount calculation
- Product availability and stock status
- Multiple product image URLs
- Filter by specific brands
- Multi-country scraping in a single run

## Use Cases

- **Price Monitoring** - Track Footlocker pricing across European markets
- **Competitor Analysis** - Compare prices and product availability
- **Market Research** - Analyze sneaker and apparel trends by region
- **Inventory Tracking** - Monitor stock availability for specific products
- **E-commerce Integration** - Feed product data to your store or app
- **Resale Research** - Find pricing differences across countries

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `countries` | array | No | `["uk"]` | Country codes to scrape: `uk`, `de`, `fr`, `nl` |
| `categories` | array | No | `["men"]` | Gender categories: `men`, `women`, `kids` |
| `productTypes` | array | No | `["shoes"]` | Product types: `shoes`, `clothing`, `accessories` |
| `brands` | array | No | `[]` | Filter by brand names (empty = all brands) |
| `maxProducts` | integer | No | `50` | Maximum products to scrape (1-1000) |
| `scrapeProductDetails` | boolean | No | `false` | Visit each product page for extra details (slower) |
| `startUrls` | array | No | `[]` | Custom URLs to scrape (overrides country/category selection) |
| `maxConcurrency` | integer | No | `3` | Parallel requests (1-10) |
| `minDelay` | integer | No | `2000` | Minimum delay between requests (ms) |
| `maxDelay` | integer | No | `5000` | Maximum delay between requests (ms) |

## Example Input

### Basic - UK Men's Shoes

```
{
    "countries": ["uk"],
    "categories": ["men"],
    "productTypes": ["shoes"],
    "maxProducts": 50
}
```

### Multi-Country Nike Products

```
{
    "countries": ["uk", "de", "fr", "nl"],
    "categories": ["men", "women"],
    "productTypes": ["shoes"],
    "brands": ["Nike"],
    "maxProducts": 100
}
```

### Full Catalog Scrape

```
{
    "countries": ["uk"],
    "categories": ["men", "women", "kids"],
    "productTypes": ["shoes", "clothing", "accessories"],
    "maxProducts": 500
}
```

## Output

Each product is returned as a JSON object with the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `productId` | string | Unique product SKU/ID |
| `name` | string | Product name/title |
| `brand` | string | Brand name (Nike, Adidas, etc.) |
| `category` | string | Product category |
| `gender` | string | Target gender (men, women, kids) |
| `price` | object | Price information (see below) |
| `sizes` | array | Available sizes |
| `colors` | array | Available colors |
| `images` | array | Product image URLs |
| `url` | string | Product page URL |
| `country` | string | Country code |
| `domain` | string | Footlocker domain |
| `inStock` | boolean | Stock availability |

### Price Object

| Field | Type | Description |
| --- | --- | --- |
| `current` | number | Current/sale price |
| `original` | number | Original price (if on sale) |
| `currency` | string | Currency code (GBP, EUR) |
| `discountPercent` | number | Discount percentage (if applicable) |

## Sample Output

```
{
    "productId": "12345678",
    "name": "Nike Air Max 90",
    "brand": "Nike",
    "category": "shoes",
    "gender": "men",
    "price": {
        "current": 149.99,
        "original": 179.99,
        "currency": "GBP",
        "discountPercent": 17
    },
    "sizes": [],
    "colors": ["White/Black", "Triple White"],
    "images": [
        "https://images.footlocker.com/..."
    ],
    "url": "https://www.footlocker.co.uk/product/nike-air-max-90/12345678.html",
    "inStock": true,
    "country": "uk",
    "domain": "www.footlocker.co.uk"
}
```

## Tips for Best Results

1. **Start small** - Test with 10-20 products before running large scrapes
2. **Use delays** - Keep default delays to avoid being blocked
3. **Single country** - Scraping one country at a time is more reliable
4. **Off-peak hours** - Run during off-peak hours for better success rates

## Integrations

Export your data in multiple formats:

- JSON
- CSV
- Excel
- XML

Or integrate directly via:

- Apify API
- Webhooks
- Google Sheets
- Zapier
- Make (Integromat)

## Limitations

- Maximum 1000 products per run
- Some products may not have all fields populated
- Availability data reflects time of scrape

## Legal Disclaimer

This actor is provided for educational and research purposes. Users are responsible for ensuring their use complies with Footlocker's Terms of Service and applicable laws. The actor should be used responsibly and ethically.