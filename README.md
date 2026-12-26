# 🚀 Alibaba Scraper

**Scrape Alibaba.com products, wholesale prices, MOQs, suppliers and buyer reviews as clean JSON — 100% free and open source.**

[![Repo stars](https://img.shields.io/github/stars/omkarcloud/alibaba-scraper?style=for-the-badge&color=yellow)](https://github.com/omkarcloud/alibaba-scraper)

Alibaba Scraper turns any Alibaba.com page into structured JSON — 12 endpoints covering product search with 16 filters, full product pages (volume price ladder, every SKU with its own price and stock, lead times, certifications), supplier profiles, buyer reviews, and reverse image search.

Perfect for **product research, price monitoring, dropshipping and supplier sourcing**. Free forever, unlimited requests, runs on your machine.

- **Rated Excellent — 4.7 based on 37 reviews** on [Trustpilot](https://www.trustpilot.com/review/omkar.cloud). Our open source work is sponsored by [1000+ devs on GitHub](https://github.com/sponsors/omkarcloud).

## 🚀 Unlimited Free Alibaba Data — Run It in 60 Seconds

1️⃣ Clone and install:
```bash
git clone https://github.com/omkarcloud/alibaba-scraper
cd alibaba-scraper
python -m pip install -r requirements.txt
```

2️⃣ Start the API:
```bash
python run.py
```

3️⃣ Get your first data:
```bash
curl "http://localhost:8000/products/search?query=raspberry+pi"
```

```json
{
  "count": 20301,
  "per_page": 48,
  "current_page": 1,
  "total_pages": 100,
  "next": "http://localhost:8000/products/search?query=raspberry+pi&page=2",
  "results": [
    {
      "id": 1601110348559,
      "title": "Original Raspberry Pi 4 Model B 1GB/ 2GB/ 4GB/ 8GB SDRAM Raspberry PI 4B",
      "link": "https://www.alibaba.com/product-detail/Original-Raspberry-Pi-4-Model-B_1601110348559.html",
      "price": { "min": 79.0, "max": 79.0, "currency": "USD", "formatted": "$79" },
      "moq": { "quantity": 1, "unit": "piece" },
      "rating": { "review_score": 5.0, "review_count": 14 },
      "supplier": { "name": "Shenzhen Silver Qiao Electronic Technology Co., Ltd.", "country_code": "CN", "years_on_alibaba": 5 }
    }
  ]
}
```

All 12 endpoints are now live at `http://localhost:8000`.

## 🔍 Exploring Parameters

The same API is hosted on Omkar Cloud, and its playground is the easiest place to try parameters and see raw responses. Once a request looks right, run it locally.

1. [Try the endpoints in the playground](https://www.omkar.cloud/tools/alibaba-scraper/playground?utm_source=github&utm_medium=readme&utm_campaign=alibaba-scraper&utm_content=exploring-parameters). Every parameter is pre-filled, so you see real data in one click. No sign-up needed.
2. [Sign up free](https://www.omkar.cloud/auth/sign-up?redirect=/tools/alibaba-scraper/playground&utm_source=github&utm_medium=readme&utm_campaign=alibaba-scraper&utm_content=exploring-parameters-sign-up) for 1,000 calls every month, no credit card.
3. Open the **Code** tab, copy the code, replace `https://alibaba-scraper.omkar.cloud` with `http://localhost:8000` and drop the `API-Key` header. It now runs against your local API.

```python
import requests

# copied from the playground, host swapped for the local API
response = requests.get(
    "http://localhost:8000/products/search",
    params={"query": "raspberry pi"},
)
print(response.json())
```


## 🚨 Use a Residential Proxy

**Alibaba rate-limits by IP, so a bare home or server IP will get blocked.** After a handful of requests you start getting `502`s ("alibaba blocked the request") that clear on their own after a few minutes. Fine for trying things out — not for real scraping.

Fix it by pointing the scraper at any residential proxy provider:

```bash
export ALIBABA_PROXY="http://username:password@proxy.provider.com:port"
python run.py
```

## 📚 Endpoints

Every path also works with an `/alibaba` prefix, and all of them are GET.

| Endpoint | Path | Returns |
|---|---|---|
| Product Details | `/products/details` | Price ladder, MOQ, every SKU with stock, images, attributes, certifications, supplier |
| Search Products | `/products/search` | 48 products/page — 16 filters: price, MOQ, rating, country, badges, certifications |
| Products By Category | `/products/by-category` | A whole category, 48/page, with the same filters |
| Search By Image | `/products/search-by-image` | Matching products from any photo URL, 20/page, with crop regions |
| Product Reviews | `/products/reviews` | Buyer reviews — rating, translated text, photos, country, supplier reply |
| Autocomplete | `/autocomplete` | Search-bar keyword suggestions |
| Categories | `/categories` | The whole category tree with IDs |
| Trending Keywords | `/trending-keywords` | What buyers are searching for right now |
| Search Suppliers | `/suppliers/search` | 20 manufacturers/page — years, badges, rating, response time |
| Supplier Details | `/suppliers/details` | Company profile — verification, factory facts, markets, payment terms |
| Supplier Products | `/suppliers/products` | Everything one supplier sells, 16/page, searchable & sortable |
| Supplier Reviews | `/suppliers/reviews` | Every review across a supplier's catalog |

Every `product`, `supplier`, `category` and `image` param takes **either an ID or the alibaba.com link** you copied from your browser. List endpoints return `count`, `per_page`, `current_page`, `total_pages` and ready-to-follow `next` / `previous` links. Prices are numbers with a separate `currency`, dates are ISO, and anything missing is `null`.

## More Scrapers by Omkar Cloud

- **[Google Maps Scraper (3,100+ GitHub Stars)](https://github.com/omkarcloud/google-maps-scraper)** — every business for any niche and location: name, address, phone, ratings, website. Up to 100K free leads a month.
- **[Website Email & Contact Scraper](https://github.com/omkarcloud/website-email-contact-scraper)** — emails, phones, 17 social platforms and the tech stack of any website.
- **[G2 Scraper API](https://github.com/omkarcloud/g2-scraper)** — G2 product pages as clean JSON: reviews, pricing, ratings, company details.
- **[Trustpilot Scraper API](https://github.com/omkarcloud/trustpilot-scraper)** — real-time Trustpilot profiles and every review for any domain.

## Support

Message us anytime and we'll solve your query within 1 working day — you talk to the engineers who built the scraper, not a support script.

[![Contact Us on WhatsApp about Alibaba Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/whatsapp-us.png)](https://www.omkar.cloud/l/alibaba-scraper-github-whatsapp)

[![Email Us about Alibaba Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/ask-on-email.png)](mailto:happy.to.help@omkar.cloud?subject=Alibaba%20Scraper%20Question)

## Love It? [Star It ⭐!](https://github.com/omkarcloud/alibaba-scraper)

Star the repo ⭐ and become my star hero!

It's just 1 click, but it means the world to me.

[![Star us on GitHub](https://raw.githubusercontent.com/omkarcloud/google-maps-scraper/master/screenshots/star-us.png)](https://github.com/omkarcloud/alibaba-scraper)
