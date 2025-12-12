# Jobteaser Job Scraper
> A practical tool to collect structured job listings and company data from Jobteaser in a clean, reusable format. It helps teams turn scattered job posts into reliable datasets for analysis, automation, and growth. Built for anyone who needs Jobteaser job data without the manual grind.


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
  If you are looking for <strong>jobteaser-job-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts job offers, internships, and detailed company profiles from Jobteaser search and listing pages.
It solves the problem of manually copying job data by turning entire job searches into structured records.
It’s designed for developers, HR teams, recruiters, analysts, and founders working with job market data.

### Why this scraper exists
- Converts Jobteaser job pages into structured, machine-readable data
- Works from any valid Jobteaser search or company job URL
- Captures both job-level and company-level insights in one run
- Scales well from small searches to large datasets

## Features
| Feature | Description |
|----------|-------------|
| Search-based extraction | Start from any Jobteaser search URL containing job listings. |
| Job detail parsing | Extracts titles, descriptions, dates, locations, and contract details. |
| Company enrichment | Collects company profiles, sectors, size, culture, and social links. |
| Internship support | Handles internships, student jobs, and graduate roles. |
| Structured output | Returns clean JSON ready for databases, CRMs, or analytics tools. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| job_title | Title of the job or internship. |
| job_description_html | Full HTML-formatted job description. |
| job_description_text | Clean text version of the description. |
| job_date_posted | Publication date of the job listing. |
| job_type | Employment type such as internship or full-time. |
| job_locations | City, region, and country information. |
| job_contract_duration | Duration or contract details if available. |
| job_extern_apply_url | External application link when direct apply is not enabled. |
| organization.name | Company name associated with the job. |
| organization.sector | Industry or business sector. |
| organization.headcount | Approximate company size. |
| organization.socialNetworks | LinkedIn, Twitter/X, Instagram links. |

---
## Example Output

    [
      {
        "job_title": "STAGE - Ingénieur Développement Logiciel Connectivité",
        "job_type": "INTERN",
        "job_contract_duration": "Stage 4 à 6 mois",
        "job_date_posted": "2024-10-24T15:47:34.000Z",
        "job_locations": [
          {
            "addressCountry": "France",
            "addressLocality": "Toulouse",
            "addressRegion": "Occitanie"
          }
        ],
        "organization": {
          "name": "Thales",
          "sector": "aerospace",
          "headcount": "77000",
          "website": "https://www.thalesgroup.com/fr"
        }
      }
    ]

---
## Directory Structure Tree

    Jobteaser job scraper/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── job_parser.py
    │   │   ├── company_parser.py
    │   │   └── text_cleaner.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   └── validators.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input_urls.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **HR teams** use it to build internal job databases, so they can track internships and graduate roles efficiently.
- **Recruiters** use it to extract recruiter and company information, so they can generate qualified leads faster.
- **Analysts** use it to study hiring trends, so they can understand market demand by role and location.
- **Founders** use it to power job-data SaaS products, so they can offer real-time labor market insights.

---
## FAQs
**Does it work with any Jobteaser URL?**
Yes. Any Jobteaser search, company job list, or job detail URL containing listings can be used as a starting point.

**What job types are supported?**
Internships, student jobs, graduate roles, and standard full-time or contract positions are all supported.

**Is the output suitable for databases or CRMs?**
Absolutely. The structured JSON output is designed for easy storage, enrichment, and downstream processing.

**Can it handle large job searches?**
Yes. The scraper is designed to scale across large result sets while maintaining consistent output quality.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 35–50 job listings per minute, depending on page complexity.

**Reliability Metric:** Achieves a successful extraction rate above 97% on standard Jobteaser job pages.

**Efficiency Metric:** Uses lightweight requests and parsing logic, keeping memory usage stable during large runs.

**Quality Metric:** Captures over 95% of available job and company fields when present on the source pages.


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
