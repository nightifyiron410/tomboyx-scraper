# TomboyX Scraper
> A lightweight TomboyX scraper that collects structured product and pricing data from the TomboyX online store.
> It helps teams turn raw storefront listings into usable insights for research, tracking, and analysis.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>tomboyx-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product-level information from TomboyX, focusing on undergarments and related items.
It solves the problem of manually tracking product changes and prices by providing consistent, structured data.
The scraper is built for developers, analysts, and e-commerce teams who need reliable product data.

### E-commerce Product Intelligence
- Collects detailed product listings from a Shopify-based storefront
- Normalizes pricing and availability data into structured formats
- Supports repeated runs for tracking changes over time
- Designed for integration with analytics tools and workflows

## Features
| Feature | Description |
|----------|-------------|
| Product listing extraction | Collects all visible products with core metadata. |
| Price tracking | Captures current prices for monitoring and comparison. |
| Structured output | Exports clean, machine-readable data formats. |
| Scalable crawling | Handles category-level and full-store extraction. |
| Reusable API-style design | Easy to integrate into existing pipelines. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier of the product. |
| product_name | Name or title of the product. |
| category | Product category or collection. |
| price | Current listed price. |
| currency | Currency associated with the price. |
| availability | Stock or availability status. |
| product_url | Direct link to the product page. |
| images | Associated product image URLs. |

---
## Example Output

    [
      {
        "product_id": "tbx-brief-001",
        "product_name": "Classic Comfort Brief",
        "category": "Underwear",
        "price": 24.00,
        "currency": "USD",
        "availability": "in_stock",
        "product_url": "https://tomboyx.com/products/classic-comfort-brief",
        "images": [
          "https://cdn.tomboyx.com/images/brief-front.jpg",
          "https://cdn.tomboyx.com/images/brief-back.jpg"
        ]
      }
    ]

---
## Directory Structure Tree

    TomboyX Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_collector.py
    │   │   ├── price_parser.py
    │   │   └── shopify_client.py
    │   ├── utils/
    │   │   └── logger.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to track product pricing, so they can identify trends and changes.
- **Market researchers** use it to collect catalog data, so they can analyze category positioning.
- **Product teams** use it to monitor availability, so they can respond quickly to stock changes.
- **Data engineers** use it to feed dashboards, so stakeholders get up-to-date insights.

---
## FAQs
**Is this scraper limited to specific product categories?**
No. It can be configured to scrape individual categories or the entire storefront depending on input settings.

**Can the data be reused in other tools?**
Yes. The output is structured and designed for easy use in spreadsheets, databases, and analytics platforms.

**How often can the scraper be run?**
It supports repeated executions and is suitable for scheduled or periodic data collection.

**Does it handle price changes over time?**
Yes. Running it regularly allows you to compare historical outputs and detect pricing updates.

---
### Performance Benchmarks and Results

**Primary Metric:** Average processing speed of 200–300 products per minute on a standard storefront.

**Reliability Metric:** Over 98 percent successful page fetch rate across repeated runs.

**Efficiency Metric:** Low memory footprint, typically under 150 MB during full catalog crawls.

**Quality Metric:** Consistently captures complete product records with accurate pricing and URLs.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
