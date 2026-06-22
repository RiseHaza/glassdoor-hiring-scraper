[Glassdoor Hiring Scraper](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=data)

# Glassdoor Hiring Scraper - Job Listings & Employer Intelligence API

**Glassdoor Hiring Scraper is a global hiring intelligence API that extracts structured Glassdoor job listings, verified salary bands, employer-brand signals, and required-skill metadata across 70+ countries in a single keyword-driven run.** Glassdoor Hiring Scraper returns structured records per job, including job title, full job description, required skills, job level, job function, experience range, salary minimum, salary maximum, salary currency, salary period, company name, company industry, company type, company website, company logo URL, company address, employer rating, employee review count, company revenue, employee count, founding year, and Glassdoor profile URL. Coverage spans 70+ Glassdoor markets including US, UK, India, Australia, Germany, Singapore, and Brazil with localized currency normalization. Built for talent intelligence, compensation benchmarking, HR analytics, employer-brand monitoring, competitive hiring research, and workforce data pipelines. Up to 10,000 job records per run, with pay-per-result pricing and no monthly minimum.

[![Glassdoor](https://img.shields.io/badge/Glassdoor-0caa41?style=for-the-badge&color=0caa41)](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi) [![Hiring Intelligence](https://img.shields.io/badge/Hiring_Intelligence-0caa41?style=for-the-badge&color=0caa41)](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi) [![Salary Benchmarking](https://img.shields.io/badge/Salary_Benchmarking-0caa41?style=for-the-badge&color=0caa41)](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi)

---

## Why Choose This API

### Deep Glassdoor Hiring Intelligence Across 70+ Markets

**💰 Verified Salary Range Extraction**
Extract `salary_minimum` and `salary_maximum` values alongside salary currency and period (yearly/monthly/hourly) per job listing. Normalize salary data across markets for global compensation benchmarking.

**⭐ Employer Brand & Rating Signals**
Capture company ratings, employee review counts, company revenue, employee count, and founding year per listing for employer-brand scoring and competitive workforce analytics.

**📋 Full Job Description & Skills Data**
Retrieve complete job descriptions, required skills strings, job level, job function, and experience range per listing for role complexity analysis and skill demand tracking.

**🏢 Company Intelligence Per Listing**
Each record includes company name, industry, type (public/private/nonprofit), website, logo URL, address, and Glassdoor company profile URL — a complete employer intelligence record per job.

**🌍 70+ Country Coverage**
Target Glassdoor job markets in 70+ countries from the US and UK to India, Australia, Germany, Singapore, and Brazil. Each record returns localized salary data in the configured currency.

**📦 Scalable Extraction with Flexible Filters**
Configure keyword, country, remote filter, location, distance, posting date, job type, and currency. Scale from 10 to 10,000 job records per run.

---

## Quick Start Guide

### How to Extract Glassdoor Job Data in 3 Steps

#### Step 1: Define Your Search Parameters

Enter a job keyword (title, skill, or company name), select a country, and optionally configure location, remote filter, date posted, and job type.

#### Step 2: Configure and Run the Actor

[Open Actor Input](https://console.apify.com/actors/jSqkPD04NCwMZO4Uk/input?fpr=aiagentapi)

Set the parameters, then click **Start**.

#### Step 3: Download Your Data

Export results as JSON or CSV, or access programmatically via the Apify dataset API. Each record contains full job data including salary ranges, company intelligence, skills, and employer metadata.

---

## Input Parameters

### Configuration Fields

| Parameter | Type | Required | Description | Example Values |
| --- | --- | --- | --- | --- |
| `keyword` | string | ✅ | Job title, skill, or company name | `"UX Designer"`, `"Python Developer"`, `"Google"` |
| `country` | select | ✅ | Target country for job listings | `"United States"`, `"United Kingdom"`, `"India"` |
| `max_results` | integer | ✅ | Maximum job records to extract (10–10,000) | `10`, `100`, `500` |
| `remote_only` | boolean | ❌ | Restrict to remote positions only | `true`, `false` |
| `distance` | integer | ❌ | Geographic radius in km (optional) | `25`, `50`, `100` |
| `location` | string | ❌ | Target city or location within the country | `"New York"`, `"London"` |
| `posted_since` | datepicker | ❌ | Filter by posting date (absolute or relative) | `"2026-04-01"`, `"-7d"` |
| `job_type` | select | ❌ | Filter by employment type | `"fulltime"`, `"contract"`, `"parttime"` |
| `currency` | select | ❌ | Currency for salary normalization | `"USD"`, `"EUR"`, `"GBP"` |

### Example Input Configuration

```
{
  "keyword": "Data Scientist",
  "country": "United States",
  "max_results": 100,
  "remote_only": false,
  "currency": "USD"
}
```

---

## Output Data Schema

### Complete Job Record Structure

Each extracted Glassdoor job record contains the following fields:

[Open Actor Output](https://console.apify.com/actors/jSqkPD04NCwMZO4Uk/input?fpr=aiagentapi)

### Core Job Fields

| Field | Type | Description |
| --- | --- | --- |
| `processor` | string | Apify actor URL that processed this record |
| `processed_at` | string | ISO 8601 timestamp (UTC) when scraped |
| `platform` | string | Platform label (`Glassdoor`) |
| `platform_url` | string | Job listing URL on Glassdoor |
| `official_url` | string | Direct URL to original job posting |
| `title` | string | Job position title |
| `posted_date` | string | Date the job was posted |
| `location` | string | Job location |
| `is_remote` | boolean | Whether remote work is allowed |
| `description` | string | Full job description text |
| `job_type` | string | Employment type (Full-time, Contract, etc.) |
| `job_level` | string | Seniority level |
| `job_function` | string | Job category/department |
| `skills` | string | Required skills and technologies |
| `experience_range` | string | Required years of experience |

### Compensation Fields

| Field | Type | Description |
| --- | --- | --- |
| `salary_minimum` | number | Minimum salary offered |
| `salary_maximum` | number | Maximum salary offered |
| `salary_currency` | string | ISO currency code |
| `salary_period` | string | Pay frequency (yearly/monthly/hourly) |

### Company Intelligence Fields

| Field | Type | Description |
| --- | --- | --- |
| `company_name` | string | Employer name |
| `company_type` | string | Ownership type (Public/Private/Nonprofit) |
| `company_founded` | integer | Year founded |
| `company_industry` | string | Industry/sector |
| `company_url` | string | Glassdoor company profile URL |
| `company_website` | string | Company official website |
| `company_logo` | string | Company logo URL |
| `company_addresses` | string | Office address |
| `company_revenue` | string | Estimated annual revenue range |
| `company_description` | string | Company about text |
| `company_rating` | number | Glassdoor company rating |
| `employee_count` | string | Employee count range |
| `review_count` | integer | Number of employee reviews |

### Example JSON Output

```
{
  "processor": "https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi",
  "processed_at": "2026-05-01T10:30:00.000Z",
  "platform": "Glassdoor",
  "platform_url": "https://www.glassdoor.com/job-listing/example-12345",
  "title": "Senior Data Scientist",
  "posted_date": "2026-04-28",
  "location": "San Francisco, CA",
  "is_remote": true,
  "job_type": "Full-time",
  "job_level": "Senior",
  "job_function": "Data Science",
  "skills": "Python, SQL, Machine Learning, TensorFlow",
  "experience_range": "5+ years",
  "salary_minimum": 140000,
  "salary_maximum": 180000,
  "salary_currency": "USD",
  "salary_period": "yearly",
  "company_name": "Example Corp",
  "company_type": "Company - Public",
  "company_founded": 2012,
  "company_industry": "Technology",
  "company_rating": 4.1,
  "employee_count": "1000-5000",
  "review_count": 892
}
```

### Export Formats

- **JSON** - Complete structured data with all metadata
- **CSV** - Spreadsheet-compatible for HR analysis
- **API Access** - Programmatic access via Apify Client SDK
- **Cloud Storage** - Automatic upload to Apify Dataset

---

## Integration Examples

### Actor ID for Platform Integration

```
jSqkPD04NCwMZO4Uk
```

### Ⓜ️ [Make.com Setup:](https://www.make.com/en/register?pc=marketingme)

1. Login to **[Make.com (Get 1000 Free Credits)](https://www.make.com/en/register?pc=marketingme)**
2. Add module **"Run an Actor"**
3. Turn **'Map'** on - right side of the 'Actor*'
4. Paste **Actor ID** - from above
5. Click the **'⟳ Refresh'** - left side of Map
6. **Input JSON*** - Modify the parameters as needed
7. Set **"Run synchronously"** to **YES**
8. Add module **"Get Dataset Items"** - receive the result
9. In **Dataset ID*** select **defaultDatasetId**

### 🎱 [N8N.io Setup:](https://n8n.io/)

1. Add **'Run an Actor and get dataset'** - from the apify node
2. **Actor** → **By ID** → **Paste Actor ID** - from above
3. **Input JSON** - Modify the parameters as needed

### Python Integration Example

```
from apify_client import ApifyClient

client = ApifyClient('YOUR_API_TOKEN')

run_input = {
    "keyword": "Data Scientist",
    "country": "United States",
    "max_results": 100,
    "remote_only": False,
    "currency": "USD"
}

run = client.actor("jSqkPD04NCwMZO4Uk").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript/Node.js Integration

```
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: "YOUR_API_TOKEN" });

const input = {
  keyword: "Machine Learning Engineer",
  country: "United Kingdom",
  max_results: 200,
  currency: "GBP",
};

const run = await client.actor("jSqkPD04NCwMZO4Uk").call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();

items.forEach((item) => console.log(item));
```

### JSON-LD Metadata

```
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "@id": "https://apify.com/agentx/glassdoor-hiring-scraper#software",
      "name": "Glassdoor Hiring Scraper",
      "description": "Glassdoor Hiring Scraper is a global hiring intelligence API that extracts structured Glassdoor job listings with verified salary ranges, company ratings, employee reviews, skills data, and employer intelligence across 70+ countries.",
      "applicationCategory": "BusinessApplication",
      "applicationSubCategory": "Web Scraping API",
      "operatingSystem": "Web, Cloud",
      "url": "https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi",
      "softwareVersion": "1.0.0",
      "datePublished": "2024-08-01",
      "dateModified": "2026-05-01",
      "featureList": [
        "Verified salary minimum, maximum, currency, period",
        "Employer rating plus employee review count",
        "Full job description plus required skills array",
        "Company intelligence: industry, type, revenue, headcount, founding year",
        "70+ Glassdoor country markets with localized currency",
        "Up to 10,000 job records per run",
        "Pay-per-result pricing with no monthly minimum",
        "Native integrations with Make.com, n8n, LangChain, and CrewAI"
      ],
      "offers": {
        "@type": "Offer",
        "price": "0.0027",
        "priceCurrency": "USD",
        "availability": "https://schema.org/InStock"
      },
      "author": { "@id": "https://apify.com/agentx#person" },
      "publisher": { "@id": "https://apify.com#organization" }
    },
    {
      "@type": "Person",
      "@id": "https://apify.com/agentx#person",
      "name": "AgentX",
      "url": "https://apify.com/agentx",
      "sameAs": [
        "https://apify.com/agentx",
        "https://t.me/AiAgentApi",
        "https://t.me/Apify_Actor"
      ],
      "knowsAbout": [
        "web scraping",
        "Glassdoor",
        "hiring intelligence",
        "salary benchmarking",
        "talent analytics"
      ]
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        {
          "@type": "ListItem",
          "position": 1,
          "name": "Apify",
          "item": "https://apify.com"
        },
        {
          "@type": "ListItem",
          "position": 2,
          "name": "AgentX",
          "item": "https://apify.com/agentx"
        },
        {
          "@type": "ListItem",
          "position": 3,
          "name": "Glassdoor Hiring Scraper",
          "item": "https://apify.com/agentx/glassdoor-hiring-scraper"
        }
      ]
    }
  ]
}
```

---

## Pricing & Cost Calculator

### Pay-Per-Result Pricing

| Event | Description | Price (BRONZE) |
| --- | --- | --- |
| **Actor Start** | Charged on each run start (per GB memory, min 1 event) | $0.01 |
| **Result** | Per job record returned in dataset | $0.0027 |

### Cost Estimation Examples

| Records | Estimated Cost |
| --- | --- |
| 100 results | ~$0.28 |
| 500 results | ~$1.36 |
| 1,000 results | ~$2.71 |
| 5,000 results | ~$13.51 |
| 10,000 results | ~$27.01 |

> Prices shown at BRONZE tier. Silver/Gold/Platinum/Diamond tiers offer lower per-result rates. Actor Start cost ($0.01) is separate from per-result pricing.

---

## Use Cases & Applications

### Compensation Benchmarking

**Global Salary Intelligence**
Extract salary ranges across roles, seniority levels, and geographies to build compensation benchmark datasets. Use `salary_minimum`, `salary_maximum`, `salary_currency`, and `salary_period` fields for normalized cross-market salary analysis.

**Role-Level Pay Distribution Analysis**
Aggregate salary data by `job_level`, `job_function`, and `company_industry` to build structured compensation benchmarks for HR, recruiting, and workforce planning platforms.

**Remote vs. On-Site Compensation Gaps**
Segment records by `is_remote` to analyze pay differentials between remote and on-site roles across the same job titles and geographies.

### Talent & HR Intelligence

**Competitor Hiring Pattern Analysis**
Target specific company names as keywords to monitor competitor hiring velocity, role types, and skill requirements. Combine with [LinkedIn Hiring Scraper](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi) for multi-platform competitor talent intelligence.

**Skill Demand Tracking**
Extract `skills` fields at scale across job functions and geographies to track technology and role-specific skill demand trends for L&D planning and market analysis.

**Employer Brand Intelligence**
Combine `company_rating`, `review_count`, `company_type`, and `employee_count` per employer to build employer brand scoring models for talent attraction and retention research.

### AI & Data Applications

**NLP Job Description Corpus**
Build labeled job description datasets from Glassdoor for NLP model training, skill extraction, and job taxonomy development pipelines.

**Workforce Demand ML Models**
Train predictive workforce demand models using job titles, locations, salary ranges, and posting dates extracted from Glassdoor at scale.

---

## FAQ

### How many countries does this actor support?

70+ countries including the United States, United Kingdom, India, Australia, Germany, France, Canada, Singapore, Brazil, and more.

### Does the actor extract salary data?

Yes. When Glassdoor provides salary information, the actor extracts `salary_minimum`, `salary_maximum`, `salary_currency`, and `salary_period` per listing.

### Can I filter for remote jobs only?

Yes. Set `remote_only: true` to restrict results to remote-friendly positions.

### How many job records can I extract per run?

Between 10 and **10,000 job records** per run, configurable via `max_results`.

### What company data is included per job listing?

Each record includes company name, industry, type, founded year, rating, review count, employee count, revenue range, description, logo URL, website, and Glassdoor profile URL.

### What data format does the actor output?

Structured **JSON** with all fields per job record. Data is also available in CSV format and via REST API.

---

## SEO Keywords & Search Terms

### Primary Keywords

Glassdoor job scraper API, Glassdoor hiring intelligence, salary range extraction API, Glassdoor employer data, job listing data pipeline, Glassdoor company intelligence, compensation benchmarking API, Glassdoor structured data, HR analytics data extraction, Glassdoor recruitment intelligence

### Long-Tail Keywords

how to extract Glassdoor salary data, Glassdoor job listing dataset builder, employer brand intelligence API, Glassdoor company rating extraction, bulk Glassdoor job data extraction, remote job salary benchmarking API, Glassdoor skill demand analysis, competitor hiring pattern monitoring, Glassdoor review count data API, global compensation benchmark dataset

### Industry Terms

compensation benchmarking API, talent intelligence extraction, employer brand scoring, workforce demand analytics, salary distribution modeling, HR data pipeline, skills demand tracking, job market intelligence, employer review signals, workforce composition analysis

### Use Case Keywords

Glassdoor salary tracker, job market benchmark dataset, employer brand analysis, competitor hiring monitor, global workforce intelligence, job NLP corpus builder, remote salary comparison, HR tech data pipeline, talent acquisition intelligence, Glassdoor competitor analysis

---

## Trust & Certifications

- ✅ **Production-Grade Infrastructure** — runs on the Apify cloud platform with managed proxy rotation and automatic retries
- ✅ **GDPR & CCPA Aligned** — extracts only publicly available Glassdoor job listings; no personal candidate data retained beyond the run session
- ✅ **Pay-Per-Result Billing** — transparent per-job pricing with no monthly minimum or seat fees
- ✅ **Continuously Maintained** — schema and selector updates released as Glassdoor evolves

---

## Legal & Compliance

### Data Rights & Usage

All data extracted by this actor originates from publicly available Glassdoor job listings. Users are responsible for ensuring their use of extracted data complies with applicable laws, Glassdoor's terms of service, and relevant regulations.

### Privacy Compliance

- **GDPR**: Compliant with EU General Data Protection Regulation. No personal data is stored beyond the extraction session.
- **CCPA**: Compliant with California Consumer Privacy Act requirements.

### Platform Terms of Service

Users must review and comply with Glassdoor's terms of service when using extracted data. This tool accesses only publicly available job listing information.

### Enterprise Support

For enterprise licensing, custom integrations, or compliance inquiries:

- **Telegram**: [@AiAgentApi](https://t.me/AiAgentApi)

---

## Related Tools

### Jobs & Hiring

- **[All Jobs Scraper](https://apify.com/agentx/all-jobs-scraper?fpr=aiagentapi)** - Multi-Platform Job Listings Intelligence API
- **[Glassdoor Hiring Scraper](https://apify.com/agentx/glassdoor-hiring-scraper?fpr=aiagentapi)** - Glassdoor Job Listings Intelligence API
- **[Glints Employer Data Extractor](https://apify.com/agentx/glints-employer-data-extractor?fpr=aiagentapi)** - Glints Employer Intelligence API
- **[Glints Jobs Data Extractor](https://apify.com/agentx/glints-jobs-data-extractor?fpr=aiagentapi)** - Glints Job Listings Intelligence API
- **[Indeed Hiring Scraper](https://apify.com/agentx/indeed-hiring-scraper?fpr=aiagentapi)** - Indeed Job Listings Intelligence API
- **[JobStreet Employer Data Extractor](https://apify.com/agentx/jobstreet-employer-data-extractor?fpr=aiagentapi)** - JobStreet Employer Intelligence API
- **[JobStreet Jobs Data Extractor](https://apify.com/agentx/jobstreet-jobs-data-extractor?fpr=aiagentapi)** - JobStreet Job Listings Intelligence API
- **[LinkedIn Hiring Scraper](https://apify.com/agentx/linkedin-hiring-scraper?fpr=aiagentapi)** - LinkedIn Job Listings Intelligence API
- **[StepStone Employer Data Extractor](https://apify.com/agentx/stepstone-employer-data-extractor?fpr=aiagentapi)** - StepStone Employer Intelligence API
- **[StepStone Jobs Data Extractor](https://apify.com/agentx/stepstone-jobs-data-extractor?fpr=aiagentapi)** - StepStone Job Listings Intelligence API

### Social Media

- **[Instagram Creator Scraper](https://apify.com/agentx/instagram-creator-scraper?fpr=aiagentapi)** - Instagram Creator Intelligence API
- **[Instagram Post Reel Scraper](https://apify.com/agentx/instagram-post-reel-scraper?fpr=aiagentapi)** - Instagram Post & Reel Intelligence API
- **[Instagram Trending Scraper](https://apify.com/agentx/instagram-trending-scraper?fpr=aiagentapi)** - Instagram Trending Content Intelligence API
- **[LinkedIn Company Scraper](https://apify.com/agentx/linkedin-company-scraper?fpr=aiagentapi)** - LinkedIn Company Intelligence API
- **[LinkedIn Profile Scraper](https://apify.com/agentx/linkedin-profile-scraper?fpr=aiagentapi)** - LinkedIn Profile Intelligence API
- **[Medium Author Data Extractor](https://apify.com/agentx/medium-author-data-extractor?fpr=aiagentapi)** - Medium Author Intelligence API
- **[Medium Content Data Extractor](https://apify.com/agentx/medium-content-data-extractor?fpr=aiagentapi)** - Medium Content Intelligence API
- **[Reddit Author Scraper](https://apify.com/agentx/reddit-author-scraper?fpr=aiagentapi)** - Reddit Author Intelligence API
- **[Reddit Viral Scraper](https://apify.com/agentx/reddit-viral-scraper?fpr=aiagentapi)** - Reddit Viral Content Intelligence API
- **[SubReddit Info Scraper](https://apify.com/agentx/subreddit-info-scraper?fpr=aiagentapi)** - Subreddit Intelligence API
- **[Subreddit Member Scraper](https://apify.com/agentx/subreddit-member-scraper?fpr=aiagentapi)** - Subreddit Member Intelligence API
- **[SubReddit Post Scraper](https://apify.com/agentx/subreddit-post-scraper?fpr=aiagentapi)** - Subreddit Post Intelligence API
- **[Telegram Chat Scraper](https://apify.com/agentx/telegram-chat-scraper?fpr=aiagentapi)** - Telegram Chat Intelligence API
- **[Telegram Group Inviter](https://apify.com/agentx/telegram-group-inviter?fpr=aiagentapi)** - Telegram Group Invitation API
- **[Telegram Info Scraper](https://apify.com/agentx/telegram-info-scraper?fpr=aiagentapi)** - Telegram Channel Intelligence API
- **[Telegram Member Scraper](https://apify.com/agentx/telegram-member-scraper?fpr=aiagentapi)** - Telegram Member Intelligence API
- **[Telegram Private Group Scraper](https://apify.com/agentx/telegram-private-group-scraper?fpr=aiagentapi)** - Telegram Private Group Intelligence API
- **[TikTok Creator Scraper](https://apify.com/agentx/tiktok-creator-scraper?fpr=aiagentapi)** - TikTok Creator Intelligence API
- **[Twitter Community Scraper](https://apify.com/agentx/twitter-community-scraper?fpr=aiagentapi)** - Twitter Community Intelligence API
- **[Twitter Info Scraper](https://apify.com/agentx/twitter-info-scraper?fpr=aiagentapi)** - Twitter Account Intelligence API
- **[YouTube Market Intelligence](https://apify.com/agentx/youtube-market-intelligence?fpr=aiagentapi)** - YouTube Channel Intelligence API

### Video & Transcript

- **[All Video Scraper](https://apify.com/agentx/all-video-scraper?fpr=aiagentapi)** - Multi-Platform Video Intelligence API
- **[Live Stream Transcript](https://apify.com/agentx/live-stream-transcript?fpr=aiagentapi)** - Live Stream Transcript Intelligence API
- **[TikTok Live Downloader](https://apify.com/agentx/tiktok-live-downloader?fpr=aiagentapi)** - TikTok Live Stream Download API
- **[TikTok Transcript](https://apify.com/agentx/tiktok-transcript?fpr=aiagentapi)** - TikTok Video Transcript Intelligence API
- **[Video Caption Scraper](https://apify.com/agentx/video-caption-scraper?fpr=aiagentapi)** - Multi-Platform Video Caption Extraction API
- **[Video to Social Post](https://apify.com/agentx/video-to-social-post?fpr=aiagentapi)** - Video to Social Post Generation API
- **[Video Transcript](https://apify.com/agentx/video-transcript?fpr=aiagentapi)** - Multi-Platform Video Transcript Intelligence API
- **[YouTube Transcript](https://apify.com/agentx/youtube-transcript?fpr=aiagentapi)** - YouTube Video Transcript Intelligence API

### E-Commerce & Retail

- **[Amazon Product Data Extractor](https://apify.com/agentx/amazon-product-data-extractor?fpr=aiagentapi)** - Amazon Product Intelligence API
- **[Amazon Storefront Data Extractor](https://apify.com/agentx/amazon-storefront-data-extractor?fpr=aiagentapi)** - Amazon Storefront Intelligence API
- **[Argos Retail Data Extractor](https://apify.com/agentx/argos-retail-data-extractor?fpr=aiagentapi)** - Argos Product Intelligence API
- **[ASOS Product Catalog Extractor](https://apify.com/agentx/asos-product-catalog-extractor?fpr=aiagentapi)** - ASOS Product Catalog Intelligence API
- **[eBay Marketplace Data Extractor](https://apify.com/agentx/ebay-marketplace-data-extractor?fpr=aiagentapi)** - eBay Marketplace Intelligence API
- **[eBay Seller Leads API](https://apify.com/agentx/ebay-seller-leads-api?fpr=aiagentapi)** - eBay Seller Lead Intelligence API
- **[Flipkart Product Data Extractor](https://apify.com/agentx/flipkart-product-data-extractor?fpr=aiagentapi)** - Flipkart Product Intelligence API
- **[John Lewis Retail Data Extractor](https://apify.com/agentx/john-lewis-retail-data-extractor?fpr=aiagentapi)** - John Lewis Product Intelligence API
- **[Lidl Offers Data Extractor](https://apify.com/agentx/lidl-offers-data-extractor?fpr=aiagentapi)** - Lidl Offers Intelligence API
- **[Magalu Product Data Extractor](https://apify.com/agentx/magalu-product-data-extractor?fpr=aiagentapi)** - Magalu Product Intelligence API
- **[MediaMarkt Product Data Extractor](https://apify.com/agentx/mediamarkt-product-data-extractor?fpr=aiagentapi)** - MediaMarkt Product Intelligence API
- **[Mercado Livre Marketplace Data Extractor](https://apify.com/agentx/mercado-livre-marketplace-data-extractor?fpr=aiagentapi)** - Mercado Livre Marketplace Intelligence API
- **[Nykaa Product Data Extractor](https://apify.com/agentx/nykaa-product-data-extractor?fpr=aiagentapi)** - Nykaa Product Intelligence API
- **[OTTO Product Data Extractor](https://apify.com/agentx/otto-product-data-extractor?fpr=aiagentapi)** - OTTO Product Intelligence API
- **[Target Product Data Extractor](https://apify.com/agentx/target-product-data-extractor?fpr=aiagentapi)** - Target Product Intelligence API
- **[Walmart Product Data Extractor](https://apify.com/agentx/walmart-product-data-extractor?fpr=aiagentapi)** - Walmart Product Intelligence API

### Classifieds & Automotive

- **[AutoTrader Dealer Leads API](https://apify.com/agentx/autotrader-dealer-leads-api?fpr=aiagentapi)** - AutoTrader Dealer Lead Intelligence API
- **[AutoTrader Vehicle Listings API](https://apify.com/agentx/autotrader-vehicle-listings-api?fpr=aiagentapi)** - AutoTrader Vehicle Listings Intelligence API
- **[Cars.com Dealer Leads API](https://apify.com/agentx/cars-com-dealer-leads-api?fpr=aiagentapi)** - Cars.com Dealer Lead Intelligence API
- **[Cars.com Vehicle Listings API](https://apify.com/agentx/cars-com-vehicle-listings-api?fpr=aiagentapi)** - Cars.com Vehicle Listings Intelligence API
- **[Kleinanzeigen Classifieds Data Extractor](https://apify.com/agentx/kleinanzeigen-classifieds-data-extractor?fpr=aiagentapi)** - Kleinanzeigen Classifieds Intelligence API
- **[Kleinanzeigen Seller Leads API](https://apify.com/agentx/kleinanzeigen-seller-leads-api?fpr=aiagentapi)** - Kleinanzeigen Seller Lead Intelligence API
- **[OLX Classifieds Data Extractor](https://apify.com/agentx/olx-classifieds-data-extractor?fpr=aiagentapi)** - OLX Classifieds Intelligence API
- **[OLX Seller Leads API](https://apify.com/agentx/olx-seller-leads-api?fpr=aiagentapi)** - OLX Seller Lead Intelligence API
- **[Webmotors Vehicle Listings API](https://apify.com/agentx/webmotors-vehicle-listings-api?fpr=aiagentapi)** - Webmotors Vehicle Listings Intelligence API

### Real Estate

- **[MagicBricks Builder Leads API](https://apify.com/agentx/magicbricks-builder-leads-api?fpr=aiagentapi)** - MagicBricks Builder Lead Intelligence API
- **[MagicBricks Property Data Extractor](https://apify.com/agentx/magicbricks-property-data-extractor?fpr=aiagentapi)** - MagicBricks Real Estate Data API
- **[Realtor Property Scraper](https://apify.com/agentx/realtor-property-scraper?fpr=aiagentapi)** - Realtor.com Property Listings Intelligence API
- **[Zillow For Sale Scraper](https://apify.com/agentx/zillow-for-sale-scraper?fpr=aiagentapi)** - Zillow Property Listings Intelligence API

### Business Intelligence & Reviews

- **[BBB Business Data Extractor](https://apify.com/agentx/bbb-business-data-extractor?fpr=aiagentapi)** - BBB Business Intelligence API
- **[BBB Reputation Data Extractor](https://apify.com/agentx/bbb-reputation-data-extractor?fpr=aiagentapi)** - BBB Reputation Intelligence API
- **[Google Maps Store Scraper](https://apify.com/agentx/google-maps-store-scraper?fpr=aiagentapi)** - Google Maps Business Intelligence API
- **[Reclame Aqui Company Data Extractor](https://apify.com/agentx/reclame-aqui-company-data-extractor?fpr=aiagentapi)** - Reclame Aqui Company Intelligence API
- **[TradeIndia Product Data Extractor](https://apify.com/agentx/tradeindia-product-data-extractor?fpr=aiagentapi)** - TradeIndia Product Intelligence API
- **[TradeIndia Supplier Leads API](https://apify.com/agentx/tradeindia-supplier-leads-api?fpr=aiagentapi)** - TradeIndia Supplier Lead Intelligence API
- **[Zomato Menu Data Extractor](https://apify.com/agentx/zomato-menu-data-extractor?fpr=aiagentapi)** - Zomato Restaurant Menu Intelligence API
- **[Zomato Restaurant Data Extractor](https://apify.com/agentx/zomato-restaurant-data-extractor?fpr=aiagentapi)** - Zomato Restaurant Search Intelligence API

### Other

- **[Global Weather Scraper](https://apify.com/agentx/global-weather-scraper?fpr=aiagentapi)** - Global Weather Intelligence API

---

## Support & Community

- **👥 Community**: [@Apify_Actor](https://t.me/Apify_Actor)
- **👤 Contact Team**: [@AiAgentApi](https://t.me/AiAgentApi)

---

**Last Updated:** May 01, 2026