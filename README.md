![API Scope — Fast Zero-Proxy Data APIs](https://raw.githubusercontent.com/API-Scope/API-Scope/main/gh-profile-hero.png)

<p align="center">
  <a href="https://apify.com/api_scope"><img src="https://img.shields.io/badge/Apify_Store-API_Scope-0EA5E9?style=for-the-badge&logo=apify&logoColor=white" alt="Apify Store"/></a>
  <a href="https://dev.to/api-scope"><img src="https://img.shields.io/badge/DEV_Community-@api--scope-0F172A?style=for-the-badge&logo=devdotto&logoColor=white" alt="DEV.to"/></a>
  <img src="https://img.shields.io/badge/Pricing-$0_on_Empty_Runs-10B981?style=for-the-badge" alt="Zero-Waste Billing"/>
  <img src="https://img.shields.io/badge/AI_Agents-MCP_Ready-8B5CF6?style=for-the-badge" alt="MCP Ready"/>
</p>

## About API Scope

**API Scope** builds fast, **zero-proxy, pre-indexed B2B, Ecommerce, Hiring-Intent, Paid-Ads, and Search-Trend APIs** designed for **Python engineers, Clay/n8n/Make automations, and MCP AI agents**.

Instead of burning `$15–$35 / 1K` on slow headless browsers, residential proxies, or `$195–$950/month` SaaS subscriptions, our index runs 24/7 behind sub-second APIs on **Apify Store** with:
- ⚡ **Sub-second pre-indexed queries** (no browser cold starts or `429` crashes)
- 🛡️ **Zero-waste Pay-Per-Event billing** (`$0.00` on empty runs, duplicates, or no-contact domains)
- 🔄 **1-Click Daily Autopilot (`only_new: true`)** with persistent deduplication
- 🤖 **Native Standby HTTP & MCP Server (`https://mcp.apify.com`)** support for Claude, Cursor & ChatGPT

---

## 🛠️ Open-Source Python Clients & Live APIs

| Open-Source Starter Repo | Live API (Apify Free Trial) | Pre-Indexed Scale | Trial Rate |
| :--- | :--- | :--- | :---: |
| [**`ats-jobs-scraper-greenhouse-ashby-workable`**](https://github.com/API-Scope/ats-jobs-scraper-greenhouse-ashby-workable) | [Career Site & ATS Jobs API (9 Portals)](https://apify.com/api_scope/career-site-ats-jobs-api) | **487,121+** live jobs · **26,949+** boards | **$1.50 / 1K** |
| [**`storeleads-alternative-shopify-woocommerce-leads`**](https://github.com/API-Scope/storeleads-alternative-shopify-woocommerce-leads) | [Shopify & WooCommerce Store Leads](https://apify.com/api_scope/shopify-woocommerce-stores-leads) | **15,238+** active stores · MX emails | **$2.00 / 1K** |
| [**`builtwith-alternative-tech-stack-email-scraper`**](https://github.com/API-Scope/builtwith-alternative-tech-stack-email-scraper) | [Tech Stack Detector & Email Scraper](https://apify.com/api_scope/contact-details-tech-stack-scraper) | **30,860+** active domains · 55+ apps | **$1.00 / 1K** |
| [**`google-ads-transparency-scraper-python`**](https://github.com/API-Scope/google-ads-transparency-scraper-python) | [Google Ads Transparency & Ad Spy](https://apify.com/api_scope/google-ads-transparency-scraper-api) | **3,474+** indexed creatives · 27+ geos | **$1.00 / 1K** |
| [**`pytrends-alternative-google-trends-api`**](https://github.com/API-Scope/pytrends-alternative-google-trends-api) | [Google Trends Fast & Breakouts API](https://apify.com/api_scope/google-trends-fast-breakouts-api) | **5,087+** breakouts · 40 countries | **$0.50 / 1K** |

*(Every Apify Free account receives `$5.00/month` in free usage credits — enough to test **2,500–10,000 real records** with zero credit card commitment.)*

---

## 📊 Empirical 2027 Market Benchmarks (Live Public Snapshot)

| Dataset | Key Finding (Dec 27, 2026) |
| :--- | :--- |
| **ATS Job Postings (`487,121` roles)** | **14.9%** (`72,768`) are fully remote; **61,510** disclose USD-normalized salaries (`$76K–$92K` Junior → `$113K–$146K` Senior → `$183K–$250K` Director). |
| **Shopify Apps (`12,610` active stores)** | **85.3%** (`4,132` / `4,845`) of MX-verified Shopify stores do **not** have Klaviyo installed (`Judge.me` leads at `14.8%`, `GTM` `12.3%`, `Klaviyo` `11.9%`). |
| **B2B Email Infrastructure (`30,860` sites)** | **Google Workspace** leads (`37.8%`), followed by Custom MX (`34.6%`), **Microsoft 365** (`21.1%`), and Enterprise Gateways (`Proofpoint`/`Mimecast`/`Barracuda` `4.3%`). |
| **Google Ads Formats (`3,474` creatives)** | **TEXT** ads lead both share (`61.4%`) and longevity (`513` days avg active), vs **IMAGE** (`23.9%` · `233d`) and **VIDEO** (`14.7%` · `184d`). |

Read the full technical guides & reproducible benchmarks on **[DEV Community (`@api-scope`)](https://dev.to/api-scope)**.

---

## 🤖 Connect All 5 APIs to Claude, Cursor or ChatGPT (MCP)

Drop this into your MCP config (e.g. `claude_desktop_config.json`) to give any AI agent instant access to all 5 live datasets:

```json
{
  "mcpServers": {
    "api-scope": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "api_scope/career-site-ats-jobs-api,api_scope/shopify-woocommerce-stores-leads,api_scope/contact-details-tech-stack-scraper,api_scope/google-ads-transparency-scraper-api,api_scope/google-trends-fast-breakouts-api"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```
