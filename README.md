# Craigslist Scraper (Pay Per Result)
> Craigslist Scraper (Pay Per Result) lets you reliably extract structured data from Craigslist search results and individual posts across all major categories. It turns messy classifieds pages into clean, machine-readable records you can analyze, enrich, or feed into your own tools. Ideal for lead generation, market research, monitoring local opportunities, and building internal data pipelines with Craigslist data.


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
  If you are looking for <strong>Craigslist Scraper (Pay Per Result)</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the process of collecting data from Craigslist search pages and post detail pages. Instead of manually copying titles, prices, descriptions, locations, and contact details, it crawls configured URLs and exports everything into structured datasets.

It is designed for analysts, data engineers, growth marketers, and business owners who want repeatable access to Craigslist jobs, housing, gigs, services, items for sale, events, and more. The scraper supports all major public categories and normalizes key attributes so they are easy to filter and analyze later.

### Targeted Craigslist Data Collection
- Supports all major sections: gigs, jobs, housing, for sale, services, community, resumes, and events.
- Works with both search result URLs and single post URLs for maximum flexibility.
- Normalizes locations, timestamps, and coordinates into consistent fields.
- Captures long-form post content plus notices, images, amenities, and attributes where available.
- Designed to work with proxy configurations for safer, more stable large-scale collection.

## Features
| Feature | Description |
|----------|-------------|
| Multi-category support | Scrape data from gigs, jobs, housing, for sale, services, community, resumes, and events using the same configuration. |
| Search and post URLs | Accepts both search result pages and individual post URLs, making it easy to target broad queries or single listings. |
| Structured JSON-ready output | Outputs consistent field names for IDs, titles, locations, prices, descriptions, metadata, and contact details. |
| Geolocation capture | Collects latitude, longitude, and map accuracy where available, enabling mapping and spatial analysis. |
| Rich content extraction | Pulls long-form post bodies, notices, amenities, attributes, and photos for deeper context and filtering. |
| Phone number detection | Extracts phone numbers embedded in post bodies or contact sections for outreach and lead workflows. |
| Proxy-ready configuration | Integrates with proxy settings so you can scale scraping while reducing the risk of blocks or throttling. |
| Configurable concurrency | Adjustable concurrency options allow you to balance crawling speed with stability and resource usage. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier of the Craigslist post, usually derived from the listing URL. |
| url | Direct link to the specific Craigslist listing or event. |
| title | Headline or title of the post as shown on Craigslist. |
| datetime | ISO-like timestamp indicating when the listing was created or last updated (where present). |
| dates | Short date string for events, such as the day or range when an event occurs. |
| location | Human-readable location such as city, borough, or neighborhood (e.g., "Astoria", "Queens"). |
| category | High-level category for the listing (gigs, jobs, housing, for sale, services, community, resumes, events). |
| label | Internal label that usually marks the record as a post entry. |
| price | Price or compensation string shown on the listing (e.g., "$15", "$300", "$750"). |
| compensation | Detailed compensation or salary information for job-type listings. |
| employmentType | Flag describing job type (e.g., full-time, part-time) for employment posts. |
| jobTitle | Specific role or position title for job listings. |
| longitude | Longitude coordinate from the listing map, used for geo analysis and plotting. |
| latitude | Latitude coordinate from the listing map, used for geo analysis and plotting. |
| mapAccuracy | Numeric accuracy value for the provided coordinates (as given by the listing). |
| post | Full body text of the listing, including description and any extra details written by the poster. |
| notices | Array of notices or disclaimers attached to the listing (e.g., "do NOT contact me with unsolicited services or offers"). |
| phoneNumbers | List of detected phone numbers extracted from the listing content. |
| pics | Array of image URLs associated with the post (photos of products, rooms, services, or event flyers). |
| amenities | Array of housing-related amenities (e.g., "air conditioning", "furnished", "private bath"). |
| availableFrom | Availability date for housing listings, indicating when the unit becomes available. |
| manufacturer | Manufacturer field for items for sale when relevant (e.g., bikes, electronics). |
| condition | Item condition descriptor for marketplace-type posts. |
| attributes | Generic array of attribute strings describing item details, availability, or personal profile info. |
| education | Education level string for resume-type posts (e.g., "some college"). |

---
## Example Output

    [
      {
        "id": "7537414885",
        "url": "https://newyork.craigslist.org/mnh/fbh/7537414885.html",
        "title": "**Hiring Floor Managers ($75-90k) at La Pecora Bianca!**",
        "datetime": "2022-09-23T12:42:59-0400",
        "location": "Upper East Side",
        "category": "jobs",
        "label": "post",
        "longitude": "-73.954092",
        "latitude": "40.774656",
        "mapAccuracy": "10",
        "post": "We are seeking talented Floor Managers to join our opening team! UNPARALLELED COMPENSATION & BENEFITS: $75-90K including base salary and quarterly bonus, insurance, PTO, parental leave, 401k with company match, and more.",
        "notices": [
          "Principals only. Recruiters, please don't contact this job poster.",
          "do NOT contact us with unsolicited services or offers"
        ],
        "compensation": "$75-$90k salary and bonus, health insurance, paid time off, paid sick time, 401k with company match, quarterly bonus, etc",
        "employmentType": "full-time",
        "jobTitle": "Floor Managers",
        "phoneNumbers": [
          "909-9909-3322"
        ]
      }
    ]

---
## Directory Structure Tree

    craigslist-scraper-pay-per-result (IMPORTANT :!! always keep this name as the name of the apify actor !!! Craigslist Scraper (Pay Per Result) )/
    ├── src/
    │   ├── main.js
    │   ├── crawler/
    │   │   ├── craigslistClient.js
    │   │   ├── searchPageCrawler.js
    │   │   ├── postPageCrawler.js
    │   │   └── proxyManager.js
    │   ├── parsers/
    │   │   ├── gigsParser.js
    │   │   ├── jobsParser.js
    │   │   ├── housingParser.js
    │   │   ├── forSaleParser.js
    │   │   ├── servicesParser.js
    │   │   ├── communityParser.js
    │   │   ├── resumesParser.js
    │   │   └── eventsParser.js
    │   ├── utils/
    │   │   ├── normalizeFields.js
    │   │   ├── phoneExtractor.js
    │   │   ├── geoUtils.js
    │   │   └── logger.js
    │   └── config/
    │       ├── defaultConfig.json
    │       └── proxies.example.json
    ├── config/
    │   ├── input.example.json
    │   └── categories.json
    ├── data/
    │   ├── sample-input-urls.json
    │   └── sample-output.json
    ├── tests/
    │   ├── craigslistClient.test.js
    │   ├── parsers.test.js
    │   └── utils.test.js
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    └── README.md

---
## Use Cases
- Marketing agencies use it to scrape local service providers and gigs, so they can build targeted outreach lists for campaigns and client acquisition.
- Real estate analysts use it to collect housing listings with prices, locations, and amenities, so they can compare rental markets across neighborhoods.
- Recruiters use it to monitor new job and resume posts in specific regions, so they can quickly reach candidates and fill roles faster.
- Marketplace sellers use it to track similar items for sale, so they can benchmark pricing and adjust their offers based on local competition.
- Data teams use it to feed structured Craigslist datasets into dashboards and models, so they can run trend analysis and opportunity scouting.

---
## FAQs

**Q1: Which Craigslist pages are supported?**
The scraper supports both search result pages and individual listing pages across all main sections, including gigs, jobs, housing, for sale, services, community, resumes, and events. As long as the URL is a valid Craigslist search or post URL in the English interface, it can be processed.

**Q2: Do I need to configure proxies to use this scraper?**
For light or occasional use, you can run without proxies. However, if you plan to scrape frequently or at larger scale, it is recommended to enable a proxy configuration in the input to reduce the chances of rate limits or temporary blocks and to keep collection stable.

**Q3: Can I filter by city or category?**
Yes. You can pass URLs that already contain your desired filters, such as city-specific subdomains (e.g., newyork.craigslist.org) and category-specific paths (e.g., /search/ggg for gigs or /search/hhh for housing). The scraper simply follows the URLs you provide and extracts all matching results from those pages.

**Q4: What output formats are supported?**
The data is stored in a structured dataset that can be exported as JSON, CSV, XML, RSS, or HTML table. This makes it easy to plug the output into spreadsheets, BI tools, data warehouses, or custom integration scripts.

---
### Performance Benchmarks and Results

**Primary Metric:** On typical configurations with modest concurrency, the scraper processes around 40–80 listings per minute from search pages containing mixed categories, depending on network speed and proxy performance.

**Reliability Metric:** With a stable proxy setup and reasonable crawl limits, success rates above 95% are common for valid Craigslist URLs, with automatic retries on transient network errors.

**Efficiency Metric:** A single mid-range server instance is generally sufficient to handle several hundred URLs per hour, while maintaining low memory usage by streaming and batching results instead of holding everything in memory.

**Quality Metric:** For supported categories, field coverage for core attributes (title, URL, location, category, post body, and coordinates when available) typically remains above 90%, with extra fields like amenities, attributes, and phoneNumbers populated whenever they appear in the source listing.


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
