![Awesome Billing & Invoicing](assets/banner.svg)

# Awesome-Billing-Invoicing

## Top Billing & Invoicing Software Ecosystem

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Billing & Invoicing



> 🌟 A curated directory of leading SaaS subscription billing platforms, usage-based metering engines, SMB invoicing suites, open-source recurring billing systems, self-hosted invoice generators, and e-invoicing standards for **Subscription Management**, **Usage-Based Pricing**, and **Automated Accounts Receivable**.



---



## 📌 Overview



As businesses adopt hybrid monetization models—combining flat recurring subscriptions, tiered seats, AI token/API usage-based metering, and automated global tax compliance—**Billing & Invoicing Platforms** serve as the core revenue infrastructure linking product usage to cash collection and ASC 606 / IFRS 15 revenue recognition.



This repository tracks the end-to-end billing, metering, and invoicing tech stack:

- ☁️ **SaaS / Hosted Platforms**: Enterprise subscription & usage-based billing engines (**Stripe Billing**, **Zuora**, **Chargebee**, **Recurly**, **Maxio**), B2B AR/AP automation (**BILL**), and SMB/freelancer invoicing platforms (**Intuit QuickBooks Billing**, **Zoho Invoice**, **FreshBooks**, **Wave**).

- 🛠️ **Open-Source GitHub Projects**: Self-hosted invoicing & client billing suites (**Invoice Ninja**, **Crater**, **Kimai**, **Akaunting**, **ERPNext**, **Odoo**), enterprise subscription & usage-based metering engines (**Kill Bill**, **Lago**, **OpenMeter**, **Flexprice**, **UniBee**), and headless PDF/XML e-invoice libraries (**Invoicer**, **PHP-Invoice**, **ZUGFeRD / Mustangproject**).

- 📑 **E-Invoicing & Revenue Standards**: Global structured invoicing protocols (`Peppol BIS 3.0`, `UBL 2.1`, `ZUGFeRD / Factur-X`, `EN 16931`, `ASC 606 / IFRS 15`) enabling automated B2B/B2G tax compliance and deterministic invoice generation.



---



## 📑 Table of Contents



- [💡 What is Billing & Invoicing Software?](#-what-is-billing--invoicing-software)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is Billing & Invoicing Software?



| Model / Layer | Core Capabilities | Primary Focus |

|:---|:---|:---|

| **Subscription & Usage Metering** | Real-Time Events, Proration & Dunning | ⚡ Rating high-volume API/AI usage events, managing mid-cycle upgrades/downgrades, automating smart payment retries, and handling global VAT/GST. |

| **SMB Invoicing & AR Automation** | Estimates, Payment Links & Reminders | 🧾 Generating branded PDF/online invoices, accepting one-click ACH/card payments, tracking overdue aging, and syncing directly to the General Ledger. |

| **Open-Source Billing & E-Invoicing** | Self-Hosted Engines & `UBL`/`Peppol` XML | 🛠️ Deploying sovereign recurring billing engines (`Kill Bill`, `Lago`, `OpenMeter`) or full SMB invoicing portals (`Invoice Ninja`, `Crater`) with zero revenue share. |



---



## 📊 Sector Overview & Market Dynamics



> The global subscription billing and invoicing software market exceeds **$16 billion** annually and is **moderately fragmented** rather than winner-take-all. Different leaders anchor distinct segments: **Stripe Billing**, **Chargebee**, and **Zuora** lead SaaS and enterprise quote-to-revenue workflows, **Intuit QuickBooks**, **Zoho Invoice**, **FreshBooks**, and **Wave** dominate SMB invoicing, and open-source engines like **Lago**, **Invoice Ninja**, **Kill Bill**, and **OpenMeter** are rapidly gaining adoption among engineering-led teams avoiding percentage-of-revenue fees.



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial SaaS platforms for subscription billing, usage-based pricing, and SMB/enterprise invoicing. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Billing Models & Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Intuit QuickBooks (Invoicing & Billing)](https://intuit.com)** | **~$180B+ Market Cap** (NASDAQ: INTU; $16B+ annual revenue) | 📗 Market-leading SMB invoicing and accounting suite featuring customizable invoices, recurring billing schedules, instant QuickBooks Payments, and automated reminders. | One-time, recurring invoices, progress invoicing, ACH & card links | **$38/month** (Simple Start); **$85/month** (Essentials); **$140/month** (Plus) + payment processing fees | **30-day free trial** with full access to unlimited invoices and recurring billing |

| **[Stripe Billing](https://stripe.com)** | **~$159B–$200B Valuation** ($8.7B+ raised; $159B–$200B tender offer valuation) | 💳 Developer-first subscription and usage-based billing engine with high-throughput meter ingestion, hosted Customer Portal, Adaptive Pricing, and Smart Retries. | Flat-rate, per-seat, tiered, high-volume usage metering, hybrid subscriptions | **0.7% of billing volume** (Pay-as-you-go) or **$620/month** (Scale plan starting at $100K/mo volume) | **Permanent Free Sandbox**; pay-as-you-go in production with no monthly base fee |

| **[Zoho Invoice](https://zoho.com)** | **Bootstrapped / Profitable** ($1B+ annual revenue across Zoho Corp) | 🟡 Completely free cloud invoicing software for freelancers and SMBs featuring automated payment reminders, time tracking, multi-currency quotes, and client portals. | One-time, recurring invoices, retainer invoices, timesheet billing | **$0/month** (100% free forever for SMBs; paid upgrades via **Zoho Billing** from **$29/month**) | **Permanent Free Forever Plan** (1,000 invoices/year, unlimited customers, zero Zoho fees) |

| **[BILL (`Bill.com` AR & Invoicing)](https://bill.com)** | **~$5.5B+ Market Cap** (NYSE: BILL; $1.3B+ annual revenue) | 🧾 Accounts Receivable and Accounts Payable automation platform offering recurring invoicing, automated collections, ACH/card portals, and ERP two-way sync. | One-time & recurring B2B invoices, batch billing, ACH/card/wire acceptance | **$45/user/month** (Essentials); **$55/user/month** (Team); **$79/user/month** (Corporate) | **30-day free trial** with full access to automated invoicing and AR workflows |

| **[Chargebee](https://chargebee.com)** | **$3.5B Valuation** ($470M+ raised, Series H unicorn) | ⚡ Enterprise-grade recurring billing and monetization platform offering catalog management, usage-based rating, smart dunning, CPQ, and RevRec. | Subscriptions, metered usage, tiered/volume pricing, hybrid entitlements | **$0/month** (Starter up to $250K cumulative billing, then **0.75%**); **$599/month** (Performance) | **Permanent Free Starter Tier** ($0/mo for first $250K cumulative billing) |

| **[Zuora](https://zuora.com)** | **~$1.7B Valuation** (Acquired by Silver Lake & GIC for $1.7B; $450M+ revenue) | 🏢 Enterprise Quote-to-Revenue suite (**Zuora Billing**, **Zuora Revenue**, **Zephr**) built for complex enterprise subscriptions, dynamic usage rating, and ASC 606 compliance. | Complex enterprise subscriptions, consumption rating, multi-entity & RevRec | **Custom enterprise pricing** (Typically **$50,000+/year** scaled by GMV and modules) | **No permanent free tier**; tailored enterprise sandbox & architecture demo |

| **[FreshBooks](https://freshbooks.com)** | **$1B+ Valuation** ($160M+ raised, unicorn) | 🧾 Invoicing-first cloud accounting platform tailored for freelancers, agencies, and service businesses with time-to-invoice conversion, retainers, and auto-billing. | One-time, recurring invoices, retainers, time/expense billing, late fees | **$23/month** (Lite, 5 billable clients); **$43/month** (Plus, 50 clients); **$70/month** (Premium) | **30-day free trial** (no credit card required) with unlimited invoice creation |

| **[Wave (Wave Financial)](https://waveapps.com)** | **~$400M+ Acquisition** (Acquired by H&R Block for $405M) | 🌊 Popular small-business invoicing and accounting software offering unlimited invoice creation, recurring billing, and online payment acceptance with zero base fee. | One-time & recurring invoices, auto-pay credit card & bank ACH payments | **$0/month** (Starter plan); **$19/month** ($170/yr Pro plan adds auto-import & unlimited receipt scans) | **Permanent Free Tier** (Unlimited estimates, invoices, and bookkeeping on Starter) |

---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Primary Focus & Capabilities | Tech Stack / License |
|:---|:---|:---|:---|
| **[ERPNext](https://github.com/frappe/erpnext)** | [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers) | Full-featured open-source ERP with accounts receivable, recurring invoicing, multi-currency billing, and tax compliance. | Python / JS · GPL-3.0 |
| **[Lago](https://github.com/getlago/lago)** | [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers) | Open-source metering and usage-based billing API built for high-volume event ingestion, hybrid subscriptions, and real-time invoicing. | Go / Ruby / React · AGPL-3.0 |
| **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** | [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers) | Self-hosted invoicing, quotes, time-tracking, and recurring billing suite for freelancers and SMBs with 40+ payment gateways. | PHP (Laravel) / Flutter · Elastic-2.0 |
| **[Akaunting](https://github.com/akaunting/akaunting)** | [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers) | Free, open-source online accounting and invoicing software for small businesses with client portals and recurring bills. | PHP (Laravel) / Vue · GPL-3.0 |
| **[Crater](https://github.com/crater-invoice/crater)** | [![GitHub_Stars](https://img.shields.io/github/stars/crater-invoice/crater?style=social&color=white)](https://github.com/crater-invoice/crater/stargazers) | Open-source web and mobile invoicing app for freelancers and small businesses to track expenses, payments, and professional invoices. | PHP (Laravel) / Vue · AGPL-3.0 |
| **[Flexprice](https://github.com/flexprice/flexprice)** | [![GitHub_Stars](https://img.shields.io/github/stars/flexprice/flexprice?style=social&color=white)](https://github.com/flexprice/flexprice/stargazers) | Developer-first open-source usage-based billing and metering platform designed for AI and SaaS pricing models. | Go / TypeScript · Apache-2.0 |
| **[Kill Bill](https://github.com/killbill/killbill)** | [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers) | Enterprise-grade open-source subscription billing and payment orchestration platform with plugin architecture and catalog management. | Java · Apache-2.0 |
| **[Kimai](https://github.com/kimai/kimai)** | [![GitHub_Stars](https://img.shields.io/github/stars/kimai/kimai?style=social&color=white)](https://github.com/kimai/kimai/stargazers) | Open-source time-tracking and invoice generation tool supporting multi-user teams, custom rates, and exportable PDF/DOCX/XLSX invoices. | PHP (Symfony) · MIT |
| **[OpenMeter](https://github.com/openmeterio/openmeter)** | [![GitHub_Stars](https://img.shields.io/github/stars/openmeterio/openmeter?style=social&color=white)](https://github.com/openmeterio/openmeter/stargazers) | Cloud-native, real-time usage metering and billing engine built on ClickHouse and Kafka for AI tokens, API calls, and cloud compute. | Go / ClickHouse · Apache-2.0 |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Billing-Invoicing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Billing-Invoicing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Billing & Invoicing**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository on GitHub
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!

---

## 🤝 How to Contribute

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new SaaS billing platforms, open-source invoicing repositories, or e-invoicing standards.

---

## ⚖️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are compiled from public sources and are subject to change. Always verify current pricing and licensing directly with each vendor or repository.
